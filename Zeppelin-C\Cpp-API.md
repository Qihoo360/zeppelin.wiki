## 使用

进入zeppelin/client，编译：

```
make
```

在output/lib 下获得libzp.a



## Example

```c++
#include <string>
#include <iostream>
#include "include/zp_cluster.h"

int main(int argc, char* argv[]) {
  // Create client with ip, port and table name, the table must be already exist, you may create table by zp_manager first
  libzp::Client* client = new libzp::Client(argv[1], atoi(argv[2]), "test");
  
  // Connect to server
  libzp::Status s = client->Connect();
  if (!s.ok()) {
    return -1;
  }
  
  // Set key value
  s = client->Set("key", "value");
  if (!s.ok()) {
    std::cout << s.ToString() << std::endl;
  } else {
    std::cout << "set ok" << std::endl;
  }
  
  // Get value by key
  std::string var;
  s = client->Get("key", &var);
  if (!s.ok()) {
    std::cout << s.ToString() << std::endl;
  } else {
    std::cout << "get " << var << std::endl;
  }
  
  // Delete key
  s = client->Delete("key");
  if (!s.ok()) {
    std::cout << s.ToString() << std::endl;
  } else {
    std::cout << "delete key" << std::endl;
  }
  
  // Remember to delete the client
  delete client;
}
```





## Interface

### **Initial**

`Client(const std::string& ip, const int port, const std::string& table);`

**Description**

> Initial Zeppelin Client

**Parameters**

> ip: One of Zeppelin Meta Server ip
>
> port: One of Zeppelin Meta Server port
>
> table: table name

**Return Value**

> Status::OK if success

**Required**

> table has been created



### **Connect**

`Status Connect()`

**Description**

> Connect the Zeppelin cluster

**Parameters**

**Return Value**

> Status::OK if success



### **Operation**

`Status Set(const std::string& key, const std::string& value);`

**Description**

> Set key value into Zeppelin，add if already exist and modify if not

**Parameters**

> key: 
>
> value:  

**Return Value**

> Status::OK if success

**Required**

> Client already Connect with the cluster



`Status Get(const std::string& key, std::string* value);`

**Description**

> Get value from Zeppelin

**Parameters**

> key: 
>
> value:  out parameter

**Return Value**

> Status::OK if success， Status::NotFound if not exist

**Required**

> Client already Connect with the cluster



`Status Delete(const std::string& key);`

**Description**

> Delete key value from Zeppelin

**Parameters**

> key: 

**Return Value**

> Status::OK if succes

**Required**

> Client already Connect with the cluster