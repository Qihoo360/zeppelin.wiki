## 背景介绍
#### Meta一致性数据

- EpochVersion：元信息版本号
- TableList：记录当前已有的Table名
- Tables：所有的Table集合，每个Table中记录其所有的Partition及节点主从对应关系
- nodes：所有的节点状态

#### 主要流程：

- 启动时或成为Leader节点时，通过InitVersion过程从Floyd恢复最新状态，包括心跳检测信息，Node的Table负责信息
- 收到来自Node的Ping信息，更新心跳检测信息，并根据Ping中的信息得到每个Node所负责partition的Offset信息
- 收到SetMaster，AddSlave，RemoveSlave命令；Ping中发现新节点；或者Cron中发现过时节点，向Update线程派送相应的操作Floyd任务
- 收到Pull命令，先通过DirtyRead确认自己的epoch是否需要更新，如果需要调用InitVersion过程。根据自己的元信息回复。
- Update线程时唯一写Floyd的线程，后台线程实现，根据不同的任务类型执行不同任务

## 需求
为了实现更直观易用的迁移扩容方式，需要Meta节点：

- 处理由管理端发来的Migrate命令，从当前的元信息状态逐步变化为目的的元信息状态
- 为简单考虑，同一时刻，针对一张表仅允许有一个Migrate过程存在，后续Migrate操作应该被Meta拒绝，同样的AddSlave，RemoveSlave及SetMaster也应该被拒绝
- 管理端可以从Meta获得当前的Migrate进度，及可以暂停Migrate过程
- Meta可以对外屏蔽Meta集群内的节点存活变化，即Meta集群内部的节点网络异常，不会导致Migrate过程中断或异常
- Migrate过程不关心Node节点的存活状态，需要注意Node节点异常可能导致Migrate过程中等偏移量的步骤无法完成

## 详细设计
#### 接口设计
1. Migrate命令：
```
 message Migrate {
     required int32 origin_epoch = 1;
     repeated RelationCmdUnit diff = 2;
 }
 optional Migrate migrate = 9;


 message RelationCmdUnit {
   required string table = 1;
   required int32 partition = 2;
   required Node left = 3;
   required Node right = 4;
 }
```
Meta集群对origin_epoch的元信息应用diff；Meta当前epoch不等于origin_epoch，拒绝；Meta当前对某个Migrate中指定的表已经存在Migrate过程，拒绝。


2. CancelMigrate命令：
```
message CancelMigrate {
  repeated string table = 1;
}
optional CancleMigrate = 10;
```
取消某个表上的Migrate过程


#### DIFF应用过程
从上面可以看到DIFF命令实际是一组Partition副本在节点间的迁移，其中left是原节点，right是目的节点，根据当前该Partition在left节点上的副本角色，有如下两种情况

##### 1，left之前是主副本：

- AddSlave将right加入该分片，拉去副本数据，同时对left阻写或缓写
- WaitOffset等待right汇报该分片的偏移量追齐主（主可能是left，也可能由于迁移已经变动）
- SetMaster设置right为新主
- RemoveSlave去掉left

##### 2， left之前是从副本：

- AddSlave将right加入该分片，拉去副本数据，同时对left阻写或缓写
- WaitOffset等待right汇报该分片的偏移量追齐主
- RemoveSlave去掉left

#### 变化聚合
可以看出DIFF应用的过程会有多个阶段，因此会有多个中间元信息版本存在，尽量合并这种变化，减少元信息的变动次数：

- 同一时刻，不同Table或同一个表不同Partition的变化合并
- AddSlave和设置阻写缓写合并
- SetMaster和RemoveSlave合并
- Meta将几秒内的变化合并成一次

#### WaitOffset过程实现
上面提到的几个变化过程，AddSlave，RemoveSlave，SetMaster实现比较简单，直接修改元信息，增加epoch，封装成对应的UpdateTask交给Update线程即可，Update线程会顺序应用这些变化并写入Floyd。
WaitOffset比较复杂，需要等待目的节点的偏移量追齐，判断是否追齐有两个可选方案：
1. 方案一，由Ping过程判断：
Meta收到Ping命令，解析其中携带的Offset信息，更新记录。针对每一个Partition判断是否有该节点对该副本的WaitOffset过程，判断如果追齐则向Update线程派发后续的SetMaster或RemoveSlave任务。
这种方案的问题是需要额外的数据接口记录所有的WaitOffset任务，并提供良好的通过Node及Partition的索引，同时会增加Ping过程的负担。

2. 方案二，由Update过程判断：
需要WaitOffset时，直接向Update线程压入WaitOffset任务，任务中指定需要达成的条件以及后续操作，Update线程执行到该任务的时候判断达成条件。
该方案会增加一些Update线程的负载，没有增加额外的数据结构及线程

3. 方案三，起专门线程判断：
WaitOffset过程其实并不直接造成元信息变化，跟其他元信息变化操作没有严格的顺序问题，所以让Update线程做有些混乱，可以另外起专门的后台线程单独处理。
该方案会增加引入新的线程，但不会造成Update线程混乱及Ping过程负担。

综上所述，更倾向方案三。

无论哪种方案，基本咯及都是判断在一定的Offset条件下将WaitOffset任务转化为普通的Task并交给Update线程，所以WaitOffset任务结构如下：
![WatiOffsetTask](http://i.imgur.com/8HjLxac.png)


#### 迁移信息持久化
迁移过程本身可能会有较长的时间，为了在发生Meta节点宕机或Meta主变化时，Migrate过程不会中断，需要将部分信息持久化到Floyd中并在主变化时恢复，同时有希望不要过多的增加Floyd的压力。

- Migrate开始时将DIFF内容全部写入Floyd
- 一个Move项完成后，从Floyd中删除该项
- 通过判断DIFF中是否还有未完成项可以知道是否有正在进行的Migrate任务
- 新主需要从Floyd中读取这些DIFF信息，并重新执行

注意Floyd中的DIFF信息需要可以方便查找操作，可能的Key为：
```
Key := table_name + partition_id + source_node + target_node  
```

#### 处理Node节点存活变化
Migrate过程中可能会有Node节点的存活状态改变，通常Migrate过程可以不管这些变化继续执行，唯一可能影响的是WaitOffset过程中，如果targe_node宕机，offset不再更新，会导致这个过程迟迟无法完成。这种情况需要等机器恢复，或者用户主动取消。
