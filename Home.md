## 引子
A2是一门基于寄存器vm的解释性语言。语法类似`lua`，`javascript`。但在本质上更加偏向于`lua`（请原谅作者对`lua`和云风的膜拜）。A2被创造出来的终极目标是：使A2解释器在性能上仅次于`lua`。为了实现这个目标，A2的`opcode`在设计上极大的借鉴了`lua`的设计。在之后的简单排序性能测试上，A2的性能表现确实很可观;-) 。在功能上A2山寨了`lua`的大部分语法及功能。`local`关键字，`..`字符串拼接，与c进行交互的api接口，`function`是一等公民，以及`closure`和`upvalue`等等，这些都会让阁下觉得这一切跟lua如此的相似。尽管在表象上跟`lua`很相似；但是在好多内部实现上跟lua不同的地方还是很多，作者并未完全精读lua的全部代码，因此在A2的实现过程中，引入了很多自己所能想到的解决方式。目前对大部分的设计还算是满意，但我相信lua的解决方案应该是更加优雅与高效。

如果阁下真的认为作者是在做一件有趣的事情的话，那会是给作者的最好答复 ;D

## 语言

### 语法约定
A2中标示符的定义可以是任何非数字开头的字母、数字、下划线组成的字符串（对大小写敏感）。符合大部分的语言对标示符的设定。

以下为关键字列表：

`local`	`if`	`else`	`function`  `return`	`continue`

`for`	`foreach`	`break`	`nil`	`in`	`true`	`false`

操作符列表:

`+`	`-`	`*`	`/`	`[`	`]`	`{`	`}`

`|`	`&`	`#`	`(`	`)`	`=`	`.`	`'`

`>` `<` `>=` `<=` `==` `!=` `!`

字符串只能用`'`单引号包含，转移字符包含`\t` tab `\n`换行 `\'`为`'`。
数字的表示为浮点，同时也可以是16进制标示。例如：`1234.5678` `0X01020304`。

### 变量
在A2中变量只被分为两种：局部变量和全局变量。全局变量文法描述:

`var := name`

实例如下：

```
a = 123
b = 'test_string'
```

局部变量文法描述:
```
local_exp := "local" (namelist | assignment_expression)
```

实例如下：

```
local a, b, c, d
local a = 'test_local'
```
局部变量和全局变量的定义与`lua`很像，局部变量的生命周期与当前被定义的代码块相同。而全局变量则是对整个环境都有效。

### 赋值
A2的赋值表达式支持多变量赋值， 实例如下:

```
a, b, c = 1, 2, 3
a, b = 1, 2, 3
a = 1
```
所有未初始化的变量的默认值均为`nil`

### 基础类型
在A2中有5种类型：`string`, `number`, `map`, `arraylist`, `function`； 其中`map`和`arraylist`为范型容器。
A2通过`'` 单引号标示一个字符串常量。字符串的拼接是通过`...` ，拼接的左右操作数可以是`number`类型。实例如下：

```
str = `aaa`
cat_str = str..'bbb'..123
print(str, cat_str)
```
number为浮点数值类型，在解释器中是通过double来标示number的类型。常量数值的标示可以有两种方式， 一种是常规的10进制表达方式
另外一种是十六进制标示，之间通过`0x 0X`来进行区分。实例如下：

```
number10  = 123.4567
number16  = 0x123ABC
``` 

   
### 分支
文法如下：

```
if_seg		::= trunk | block
if			::=	'if' '(' exp ')' if_seg

elseif_per	::= if | elseif
elseif		::=	elseif_per 'elseif' '(' exp ')' if_seg

else 		::= elseif_per 'else' if_seg
```
实例如下:

```
if(a>b)
	print('a>b')
else if(b>c){
	print('b>c')
}
else
	print('end')
```

对于`if/else` 语句，与大多数的类C语言相同，对于代码段符号`{ }`对于单行表达式来说，可以省略。相信大部分的类C程序员会喜欢这个语法糖;-)

### 循环  
在A2中循环语句有两种方式:`for` 和 `foreach` ，`for`循环可以用来设置每次迭代的步长，`foreach` 循环用来遍历容器对象。

`for` 文法如下：
```
for			::= 'for' '(' name '=' exp ',' number ')' block
```
实例：
```
for(i=0, count, 1){
	print(i)
}
```
对于for循环的第一个表达式必须是单个赋值表达式，`i`这个变量是局部变量，只会对当前`for`循环内可见。 `count` 必须是number类型的变量，标示着
此循环需要迭代的次数，最后一个表达式，必须为数字常量，标示着步长。

`foreach` 文法如下：
```
foreach		::= 'foreach' '(' name ',' name 'in' exp ')' block
```
实例:
```
foreach(k,v in map){
	print(k, v)
}
```

`foreach` 循环多用于对容器的遍历，这个容器可以是个`map`，也可以是个`arraylist` 每次迭代将会把容器的`key`和`value`(对于`arraylist`来说
`key`就相当于索引`index`)返回。`k, v` 这两个变量也只在`forreach`内部有效。





