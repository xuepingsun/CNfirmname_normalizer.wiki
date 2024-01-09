Welcome to the CNfirmname_normalizer wiki!

This project aims to create a library that can be used to normalize firm names for Chinese firms.

The input includes: name, address 
the output is a unique identifier that follows the current format 

# Challenges
Reported firm data usually have the problem of one firm using multiple names and multiple addresses, due to manual factors.

- for example, 广东欧珀移动通信有限公司 and 广东OPPO移动通信有限公司 are the same firm 
  >公司简称往往是人们根据习惯约定而成的，没有标准的形式。比如【深圳市腾讯计算机系统有限公司】的简称是【腾讯】，这种用公司全称的某一部分作为简称很容易通过字符串包含的方式来匹配。但是很多公司的简称是其它形式，比如【中国银行股份有限公司】的简称是【中行】，【中国石油化工有限公司】的简称是【中石化】，这种取公司全称中不同部分拼接而来的简称很难直接通过字符串模糊匹配取得较好的效果。另外有些公司的简称可能存在多种，比如【中国东方航空有限公司】有人简称【东航】，也有人简称【东方航空】。

总之，各式各样的简称形式导致字符串匹配时很难正确识别。传统的解决办法通常是维护一个公司全称和简称的 Mapping 关系作为常识库，但如果仅仅依靠常识库来解决，由于公司数量众多而且随时间而变化，维护和更新常识库就会成为一个很大的问题。
- all of the following address refers to the same location 
  
```'518129 广东省深圳市龙岗区坂田华为总部办公楼',
 '518129广东省深圳市龙岗区坂田华为总部办公楼',
 '518129 广东省深圳市龙岗区坂田华为基地B区2号楼',
 '518129 广东省深圳市龙岗区坂田华为基地总部办公楼',
 '518129 中国广东省深圳市龙岗区坂田华为总部办公楼',
```


This [article](https://cdc.tencent.com/2020/08/30/%E5%A6%82%E4%BD%95%E6%9C%89%E6%95%88%E7%9A%84%E8%BF%9B%E8%A1%8C%E5%85%AC%E5%8F%B8%E5%90%8D%E7%A7%B0%E5%8C%B9%E9%85%8D/) discusss the convention for naming firms in China. According to it,

**considerations**
- try to use open source lib as much as possible 

#steps
## step 1: tokenize and tag name
     - R: Region
     - X: firm keyword
     - I: Industry
     - O: organization suffix 
## Step 2: reformat the firm's name as RX|XI|XO 

## Step 3: matching based on reformated name


 _alternative:using ```fuzzy```_
    ```score=0.7*matching_firmkeyword_score+0.2*matching_region_score+0.1*matching_industry_score```







