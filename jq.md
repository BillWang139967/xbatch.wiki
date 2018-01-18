# jq 命令使用文档

<!-- vim-markdown-toc GFM -->
* [1 安装 jq](#1-安装-jq)
    * [1.1 编译安装](#11-编译安装)
    * [1.2 直接下载可执行文件](#12-直接下载可执行文件)
* [2 使用](#2-使用)
    * [2.1 格式化 json](#21-格式化-json)
    * [2.2 根据 key 查询 json 的值](#22-根据-key-查询-json-的值)
    * [2.3 查询 json 里面的数组](#23-查询-json-里面的数组)
        * [查询对象的所有值.[]](#查询对象的所有值)
        * [多条件使用，分开](#多条件使用分开)
        * [管道符号|](#管道符号)
        * [把查询结果包装成一个对象 (object)-- 使用{}符号](#把查询结果包装成一个对象-object---使用符号)
    * [2.3 运算符](#23-运算符)
        * [加法 + 运算符](#加法--运算符)
        * [减法 - 运算符](#减法---运算符)
            * [乘法*除法运算符](#乘法除法运算符)
        * [length](#length)
        * [keys and keys_unsorted](#keys-and-keys_unsorted)
        * [has(key)](#haskey)
        * [in](#in)
        * [del](#del)
        * [to_entries, from_entries, with_entries](#to_entries-from_entries-with_entries)
        * [select](#select)

<!-- vim-markdown-toc -->

## 1 安装 jq
### 1.1 编译安装
```
# 打开 https://github.com/stedolan/jq/releases
# 找到 Source code (tar.gz), 点击并下载
tar xvf 压缩包
cd jq 目录
./configure && make && sudo
```
### 1.2 直接下载可执行文件

```
https://stedolan.github.io/jq/download/
```
## 2 使用
### 2.1 格式化 json
不加任何选项和表达式的作用是格式化 json 字符串，比较实用
```shell
echo '{"key":"va", "key2":"val2"}'|jq  #格式化 echo 里面的 json
cat t.txt|jq                           #格式化 t.txt 里面的 json
jq . t.txt                             #jq 打开文件，并格式化 t.txt 里面的 json
```

### 2.2 根据 key 查询 json 的值
根据 key 查询 json 可以写成.key, 如果 key 是特殊的字符，比如全数字需要用引号括起来：."key"
.foo.bar 的形式类似于 shell 的管道符|,.foo.bar 等于.foo|.bar
````
echo '{"foo": 42, "bar": "less interesting data"}'|jq '.foo'
42    #如果 key 对应的 val 存在则输出 val

echo '{"notfoo": true, "alsonotfoo": false}'      |jq '.foo'
null  #如果 key 对应的 val 值不存在则输出 null

echo '{"111":"222", "333":"444"}'|jq '.["111"]'
"222" #输出

echo '{"111":"222", "333":"444"}'|jq '."111"' #效果和上面一条一样
"222" #输出
```
### 2.3 查询 json 里面的数组
.[index] 查询一个值，需要注意的是，json 的数组是第 0 开始计数的，.[index] 查询第 index+1 个元素
.[2] 就是查询第 3 个元素

.[start:end] 选取一个范围内的数组，包含 start 不包含 end
.[2:10] 就是查询下标为 2（包含下标 2)

.[:end] 选取 end 之前的元素（不包含 end 索引）
.[:2] 输出就是下标为 0,1 的元素

.[-index:] index 前面有 - 号，表示倒过来的第 index 个，这时候的 -index: 是从 -1 开始计数的后面的元素
.[-2:] 就是倒数第 1 到 2 元素的所有元素

.[-index] 倒数第 index 个元素
到下标到 10（不包含 10) 范围内的数组
```
#查询数组第 1 个元素
echo '[{"name":"JSON", "good":true}, {"name":"XML", "good":false}]' |jq '.[0]'
#输出
{
  "name": "JSON",
  "good": true
}

#查询第 3 个元素，需要注意的是数组的下标是从 0 开始算的
'[{"name":"JSON", "good":true}, {"name":"XML", "good":false}]' |jq '.[2]'
#输出
null

#查询下标为 2 到 3 之间的元素
echo '["a","b","c","d","e"]'|jq '.[2:4]'
#输出
[
  "c",
  "d"
]

#查询下标为 3 之前的元素
echo '["a","b","c","d","e"]'|jq '.[:3]'
#输出
[
  "a",
  "b",
  "c"
]

#查询倒数第 1-2 个元素
echo '["a","b","c","d","e"]'|jq '.[-2:]'

#输出
[
  "d",
  "e"
]

#查询倒数第 2 个元素
jq '.[-2]'

#输出
"d"
```

#### 查询对象的所有值.[]
可以使用.[] 语法，查询 json 对象的所有值

```shell
#拿到 key 的 val 以及 key2 的 val2
echo '{"key":"val", "key2":"val2"}'|jq '.[]'
#输出
"val"
"val2"

#拿到 key 的 val（一个 object),key2 的 val
echo '{"key":{"key3":"val3", "key4":"val4"}, "key2":"val2"}'|jq '.[]'
#输出
{
  "key3": "val3",
  "key4": "val4"
}
"val2"

#拿到 json 数组里面的值
echo ' [{"name":"JSON", "good":true}, {"name":"XML", "good":false}]'|jq '.[]'
#输出
{
  "name": "JSON",
  "good": true
}
{
  "name": "XML",
  "good": false
}
```

#### 多条件使用，分开
如果要写多个过滤条件使用，号，现输出，左边的结果在输出，右边的结果
```shell
echo '{"foo": 42, "bar": "something else", "baz": true}'|jq '.foo,.bar,.baz'
#输出
42
"something else"
true

#.key 和 [] 表达式可以组合使用
echo '{"user":"stedolan", "projects": ["jq", "wikiflow"]}'|jq '.user,.projects[]'
#输出
"stedolan"
"jq"
"wikiflow"

#可以使用，一次查询数组里的多个元素
echo '["a","b","c","d","e"]'|jq '.[4,3]'
#输出
"e"
"d"
```

#### 管道符号|
shell 里面的|是连接各个 shell 命令的通道，像大管道套小管道，过滤器就是命令，可以很方便的过滤出想要的数据来
jq 里面也有|符号
```
#可以先用.[] 拿到值，再使用|（管道）拿到 name
echo '[{"name":"JSON", "good":true}, {"name":"XML", "good":false}]'|jq '.[] | .name'
#输出
"JSON"
"XML"

######把查询结果包装成一个数组 (array)-- 使用 [] 符号
[] 在 jq 里面表示数组，可以现查询再使用 [] 把查询结果包装成数组
echo '[{"name":"JSON", "good":true}, {"name":"XML", "good":false}]'|jq '[.[]|.name]'
#输出
[
  "JSON",
  "XML"
]

```

#### 把查询结果包装成一个对象 (object)-- 使用{}符号

```
#修改 json 的 key 名
echo '{"user":"stedolan","titles":["JQ Primer", "More JQ"]}'|jq '{user1: .user, title2: .titles}'
#输出
{
  "user1": "stedolan",
  "title2": [
    "JQ Primer",
    "More JQ"
  ]
}

#如果其中一个表达式产生多个结果，那最终生成的 json 也有多个结果
#其中.titles[] 会查询出两个结果，那最终生成的 json 也是两个
echo '{"user":"stedolan","titles":["JQ Primer", "More JQ"]}'|jq '{user, titles:.titles[]}'
#输出
{
  "user": "stedolan",
  "titles": "JQ Primer"
}
{
  "user": "stedolan",
  "titles": "More JQ"
}

#如果想使用原来的 json 某个 key 的值作新的 json 的 key, 可以使用 (.key) 语法
echo '{"user":"stedolan","titles":["JQ Primer", "More JQ"]}'| jq '{(.user): .titles}'
#输出
{
  "stedolan": [
    "JQ Primer",
    "More JQ"
  ]
}
```

### 2.3 运算符
jq 的运算符会根据参数（数字，数组，字符串）的不同，有不同的形为，jq 不会做隐式类型转换，如果把 string 添加到一个 object
就会报错

#### 加法 + 运算符
+ 运算符需要两个相同输入，并把结果加在一起
 * 数字常规的加法
 * array 拼接成一个大的数组
 * string 拼接成一个大的 string
 * object 也是合并操作，如果有两个 key 相同的 object 新的覆盖旧的

null 可以与任何值相加，返回另外一个值
```
#数字相加
echo '{"a":1}'|jq '.a + 1'
#输出
2

#array 相加
echo '{"a": [1,2], "b": [3,4]}'|jq '.a+.b'
#输出
[
  1,
  2,
  3,
  4
]

#string 相加
echo '{"a": "hello", "b": "world"}'|jq '.a+.b'
#输出
"helloworld"

#object 相加
echo null|jq '{a: 42} + {b: 2} + {c: 3} + {a: 1}'
#输出
{
  "a": 1,
  "b": 2,
  "c": 3
}

#有空值相加的情况
echo '{"a": 1}'|jq 'null +.a'
#输出
1

echo '{}'|jq '.a+1'
#输出
1
```

#### 减法 - 运算符
- 号运算符用于数字，用于数组，会在第一个数组删除第二个数组中出现的所有项
```shell
#数字相减
echo '{"a":4}'|jq '4 - .a'
#输出
0

#数组相减
echo '  ["xml", "yaml", "json"]' |jq '. - ["xml", "json"]'
#输出
[
  "yaml"
]
```

##### 乘法*除法运算符
* / 只能用在数字类型上
```shell
echo 5|jq '10 / . * 3'
#输出
6
```

#### length
length 用于不同类型值的长度
 * string: 返回字符串中字符的个数，如果有中文返回中文的个数
 * array: 返回数组元素的个数
 * object: 返回键 - 值对的个数

```
echo '["郭", [1,2], "string", {"a":2}, null]'| jq '.[]|length'
#输出
1
2
6
1
0
```

#### keys and keys_unsorted
keys 可以返回 json 键名数组，其中 keys 与 keys_unsorted 区别是 keys 返回的数组是排过序的
keys_unsorted 返回的数组是不排序
当 json 的顶层元素是数组时，keys 返回数组的下标

```
echo '{"abc": 1, "abcd": 2, "Foo": 3}'|jq 'keys'
#输出
[
  "Foo",
  "abc",
  "abcd"
]

echo '{"abc": 1, "abcd": 2, "Foo": 3}'|jq 'keys_unsorted'
#输出
[
  "abc",
  "abcd",
  "Foo"
]

echo '["aaa", "bbb", "ccc"]'|jq 'keys'
#输出
[
  0,
  1,
  2
]

```
#### has(key)
返回输入的 json 对象是否有给定的 key, 或者数组存在指定的索引，有返回 true, 没有返回 false

```
echo '[{"foo":123, "abc":456}, {"cde":789, "fgh":111}]' |jq 'map(has("foo"))'
#输出
[
  true,
  false
]
echo '[[0,1], ["a","b","c"]]'|jq 'map(has(2))'
#输出
[
  false,
  true
]
```
#### in
检查输入的键是否在对象中，或者输入的索引存在数组中，有返回 true, 没有返回 false, 本质上是反过来的 has
```
echo '["foo", "123"]'|jq '.[]|in({"foo":123})'
#输出
true
false

echo '[2, 3]'|jq '.[]|in(["a", "b", "c"])'
#输出
true
false
```
#### del
del 用来删除 json 对象的键和值
```
#删除一个键值对
echo '{"aaa": 111, "bbb": 222, "ccc":33}'|jq 'del(.aaa)'
#输出
{
  "bbb": 222,
  "ccc": 33
}

#删除多个键值对
echo '{"aaa": 111, "bbb": 222, "ccc":33}'|jq 'del(.["aaa", "bbb"])'
#输出
{
  "ccc": 33
}

#根据下标删除数组元素
echo '[111, 222, 33]'|jq 'del(.[1,2])'
#输出
[
  111
]

```
#### to_entries, from_entries, with_entries
 * to_entries 把 json 对象转成键 - 值对数值
 * from_entries 键 - 值对数组转成 json 对象
 * with_entries 是 to_entries | map(foo) | from_entries 的缩写

```
echo '{"aa":11, "bb":22}'|jq 'to_entries'
#输出
[
  {
    "key": "aa",
    "value": 11
  },
  {
    "key": "bb",
    "value": 22
  }
]

echo '[{"key" : "aa", "value": "11"}, {"key":"bb", "value": "22"}]'|jq 'from_entries'
#输出
{
  "aa": "11",
  "bb": "22"
}

#修改 key 名
echo '{"a": 1, "b": 2}'|jq 'with_entries(.key |= "student_" + .)'
#输出
{
  "student_a": 1,
  "student_b": 2
}

```
#### select
select 是过滤器，里面可以写表达式
```
#选择数组里面的偶数
echo [1,2,3,4,5,6]|jq 'map(select(.%2 == 0))'
#输出
[
  2,
  4,
  6
]

echo  '[{"id": "first", "val": 1}, {"id": "second", "val": 2}]'| jq '.[]|select(.id=="first")'
#输出
{
  "id": "first",
  "val": 1
}
```