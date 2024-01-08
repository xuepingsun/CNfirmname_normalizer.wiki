Welcome to the CNfirmname_normalizer wiki!

This project aims to create a library that can be used to normalize firm names for Chinese firms.

The input includes: name, address 
the output is a unique identifier that follows the current format 

# Challenges
Reported firm data usually have the problem of one firm using multiple names and multiple addresses, due to manual factors.

- for example, 广东欧珀移动通信有限公司 and 广东OPPO移动通信有限公司 are the same firm 
- all of the following address refers to the same location 
  
```'518129 广东省深圳市龙岗区坂田华为总部办公楼',
 '518129广东省深圳市龙岗区坂田华为总部办公楼',
 '518129 广东省深圳市龙岗区坂田华为基地B区2号楼',
 '518129 广东省深圳市龙岗区坂田华为基地总部办公楼',
 '518129 中国广东省深圳市龙岗区坂田华为总部办公楼',
```
