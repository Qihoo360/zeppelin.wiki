## Example

```php
<?php

$zp = new Zeppelin("127.0.0.1", 9221, "test1");
$times = 10000000;
while($times--) {
  $num = rand(10, 1000);
  $ret = $zp->Set("key1", $num);
  if ($ret == false) {
    echo "Set Error". PHP_EOL;
    break;
  }
  $val = $zp->Get("key1");
  if ($val == false || $val != $num) {
    echo "Error, num: ". $num. " val: ". $val. PHP_EOL;
    var_dump($val);
    break;
  }
  $ret = $zp->Delete("key1");
  if ($ret == false) {
    echo "Delete Error". PHP_EOL;
    break;
  }

  $val = $zp->Get("key1");
  if ($val != false) {
    echo "Error, expect false, but: ". " val: ". $val. PHP_EOL;
    var_dump($val);
    break;
  }

}
```





## Interface

***
`Zeppelin("127.0.0.1", 9221, "table_name");`

**Description**

> Initial Zeppelin Client

**Parameters**

> ip: One of Zeppelin Meta Server ip
>
> port: One of Zeppelin Meta Server port
>
> table: table name

**Return Value**

> Always Success


***
`Set("key", "value");`

**Description**

> Set key value into Zeppelin，add if already exist and modify if not

**Parameters**

> key: 
>
> value:  

**Return Value**

> TRUE if success, otherwise return FALSE


***
`Get("key");`

**Description**

> Get value from Zeppelin

**Parameters**

> key: 

**Return Value**

> return VALUE if success， return FALSE if not exist


***

`Delete("key");`

**Description**

> Delete key value from Zeppelin

**Parameters**

> key: 

**Return Value**

> TRUE if success, otherwise return FALSE