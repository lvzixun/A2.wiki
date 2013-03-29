## 引子
A2是一门基于寄存器vm的解释性语言。语法类似`lua`，`javascript`。但在本质上更加偏向于`lua`（请原谅作者对`lua`和云风的膜拜）。A2被创造出来的终极目标是：使A2解释器在性能上仅次于`lua`。为了实现这个目标，A2的`opcode`在设计上极大的借鉴了`lua`的设计。在之后的简单排序性能测试上，A2的性能表现确实很可观;-) 。在功能上A2山寨了`lua`的大部分语法及功能。`local`关键字，`..`字符串拼接，与c进行交互的api接口，`function`是一等公民，以及`closure`和`upvalue`等等，这些都会让阁下觉得这一切跟lua如此的相似。尽管在表象上跟`lua`很相似；但是在好多内部实现上跟lua不同的地方还是很多，作者并未完全精读lua的全部代码，因此在A2的实现过程中，引入了很多自己所能想到的解决方式。目前对大部分的设计还算是满意，但我相信lua的解决方案应该是更加优雅与高效。

此文主要是对A2语法的一个说明和描述，
如果阁下真的认为作者是在做一件有趣的事情的话，那么作者将会觉得那是最好的祝福 ;D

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
A2中目前只有单行注释, 单行注释通过 ` # ` 来标示(延续了alex的风格;-))。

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
在A2中有5种类型：`string`, `number`,`bool`,`nil`, `map`, `arraylist`, `function`； 其中`map`和`arraylist`为范型容器。
在此只解释下基础类型`string`,`number`,`bool`,`nil`。其他类型会在后序提出 `;-)`.

A2通过`'` 单引号标示一个字符串常量。字符串的拼接是通过`..` ，拼接的左右操作数可以是`number`类型。实例如下：

```
str = `aaa`
cat_str = str..'bbb'..123
print(str, cat_str)
```
`number`为浮点数值类型，在解释器中是通过`double`来标示`number`的类型。常量数值的标示可以有两种方式， 一种是常规的10进制表达方式
另外一种是十六进制标示，之间通过`0x 0X`来进行区分。实例如下：
```
number10  = 123.4567
number16  = 0x123ABC
```

`bool`为布尔类型，只有`true`和`false`两个值。

`nil`为空值。



### `map`类型
顾名思义，`map`这个数据类型标示的是`key/value`这样的集合。文法标示如下：
```
map_key		::= number | name
map_value	::= exp
map_kv		::= map_key'='map_value
map	   	::= '{'[map_kv{','map_kv}']'}'
```

实例如下：
```
map = {
	 key = 'str',
	 1122 = 3
}
```
`map`的`key`值可以`string`和`number`。`value`可以是任何数据类型。 访问key对应的value的方式如下:
```
print(map['key'], map.key, map[1122])
```
阁下在此可能疑惑对于`map['key']` 和 `map.key`有何区别。这两个标示方式一样的， 只是作者实现的一个语法糖，对与`key`值的访问，可以通过`[ ]`
进行访问，也可以通过` . `访问。`map`的`key`值可以是`number`类型，但是在其`map`的内部实现上与`arraylist`的实现是完全不一样的，`number key` 与 `string key`  一样都是做散列处理。而不像`arraylist`那样连续存储。你可以通过内置函数`add(map, key, value)`这样动态的对`map`添加`key/valye`。同时也可以通过`len(map)`获得当前`map`中`key/value`对的个数。

### `arraylist`类型
`arraylist`是A2的动态数组,存储类型为范型，文法如下：
```
array  	::= '['[exp{','exp}]']'
```

实例：
```
array = []
array = [1, 2, 'string', {}, []]
```
阁下同样可以通过`add(array, value)` 函数向`array`的尾部添加元素。自然也可以通过`len(array)`获得`array`的元素个数。

### `function`和闭包
`function` 在A2中是一等公民，与`string`,`number`同属基础类型。 文法如下：
```
arg 		::= name|'...'|name{',' name}[',' '...'] 
function	::= 'function' [name]'('[arg]')''{'segment'}'
```
阁下可以创建匿名`function`(闭包)，可以在function内部定义`function`，同时内层`function`可以获得外部`function`的变量（`upvalue`）读写权.
`function`返回值可以是多个，每个返回值之间用` , `隔开。返回的变量可以是任意类型，自然，也可以是一个`closure`(闭包)也可以是基础变量。

实例如下：

```
function func(a, b){
	print(a, b)
	return a+b
}

function func(a, b){
	return a, b
}

function func(a, b){
	return function (){
		return a, b
	}
}

function func(a, b){
	local _func = function (a){
		print(a)
	}
	_func(1)
}

function func(){
	return 1, 2, 3
}

a, b, c = func() # a= 1, b=2, c=3
```

`function`的可变参数是通过`...`来标示，`...`必须是最后一个形参。对于可变参的访问，需要在函数内部使用`_args[idx]`来访问。`idx`的索引是`0`开始。
对于可变参数的标示，解释器内部会将其放置到一个名叫`_args`的`arraylist`里面。


### 算术表达式
在A2中包含如下算术：
```
 +  # 加
 -  # 减
 *  # 乘
 /  # 除
 () #括号表达式
```
实例如下:
```
exp = (1+2)*3/(4+2)
```

### 逻辑表达式
包含如下逻辑表达式:
```
>=  # 大于等于 
<=  # 小于等于
>   # 大于
<   # 小于
!=  # 不等于
!   # 非
==  # 等于

|   # 或
&   # 与
```
所有的逻辑表达式的返回值都为`true`或者`false` 其中`&` 要高于 `|`。
实例如下：
```
print(1>2 | 3>5 | 'str'=='str' & a==false)
```



### 分支
文法如下：
```
if_seg		::= trunk | block
if		::= 'if' '(' exp ')' if_seg

elseif_per	::= if | elseif
elseif		::= elseif_per 'elseif' '(' exp ')' if_seg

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
在A2中循环语句有两种方式:`for` 和 `foreach` ，`for`循环可以用来设置每次迭代的步长，`foreach` 循环用来遍历容器对象。在循环中存在两个关键字`break`跳出当前循环，`continue`跳出单层循环。

`for` 文法如下：
```
for		::= 'for' '(' name '=' exp ',' number ')' block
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

### 内置`print`函数
`print`为A2解释器的打印函数，参数是可变的。可以接受任意类型的参数。实例如下：
```
print(1, 2, 'str', [11,22], {}, function(){return})

#输入： 1 2 str array:0x7f9ff940b520 map:0x7f9ff940b760 closure:0x7f9ff940b7a0 
```
对于`map` , `arraylist`, `function` 这些类型，仅仅会打印出相应的内部对象地址。
无返回值。

### 内置`type`函数
`type`为A2解释器的内部类型参数，返回值为`string`。 实例如下：
```
print(type(1), 
	type('str'), 
	type([11,22]), 
	type({}),
 	type(function(){return})
)

# 输出结果：number string array map closure 
```
阁下应该能发现 type的函数返回值为`'number'`, `'string'`, `'array'`, `'map'`, `'closure'`。

### 内置`eve`函数
`eve`（夏娃）这个是神奇的函数，如果阁下了解`js`中的`eval` 函数的话，就应该很容易理解`eve`函数。它的作用就是解析一段A2源代码字符串，并执行输出。
实例如下：
```
print('kiss')
eve(' print(1234)')
print('goddess')

# 执行结果如下：
# kiss
# 1234
# goddess
```
妳原本不叫`eve`，女神也早已不在~~

### Ann, do not forget your dreams.
当李安要抛弃当导演，而去要做程序员时，他的妻子在早晨将要上班车时对他说：安，不要忘记你的梦想。很喜欢这句话~~ 
彩蛋函数`kiss()`.
```
print(kiss())
```
输出：
```
alex-2 powered by zixun.

:eve is not eve.
:Ann, do not forget your dreams.
```