python笔记
==========
# 20181021 
**格式符**  
%r：输出任意字符，布尔型的数据也可以，repr()输出，除了对象内容，还展示出对象的数据类型信息，很好地用于debug。  
%d：整数  
%s：字符，用于向用户显示输出的。  

**代码：**

    print("He is %r inches tall." % 35)  
    print("He is %s eyes."% 'brown')  
**浮点数四舍五入：** 

    round

**注意事项：**  
单引号用来写比较短的字符或字符串，双引号比较长；   
每一行的代码的长度不超过80个字符；  
input()：从命令行接收任意型输入，返回的是字符串  
# 20181029  
IDLE 是python shell(外壳)，相当于windows的cmd，在IDLE中alt+N返回上一条命令，alt+P返回下一条命令。  
python的内置函数（Built-in functions）input函数返回的是字符串类型。 
字符串中反斜杠\的打印，可以加\作为转义字符，可以在整个字符串前加r，表示原始字符，但字符串末尾不能有\，适用于有很多中间反斜杠的情况：

    str=r"\dhhdh\dhdhh"
    print(str)
结果为：

    \dhhdh\dhdhh    
# 20181102
生成随机数的模块：random  
有函数randint()  

    import random
    a=random.randint(1,10) #返回一个1到10之间的整数  
python3 的整型包括了长整型  

True表示1，False表示0，可以进行运算，但实际不要这么做

    >>True+True
    2
类型转化：浮点数转化为整数采用截断处理

    # int(),float(),str() 
    >>int(5.99)
    5
    >>int('520')
    520
python 可以用内置函数作为变量名，不会报错，但之后再用这个内置函数就不行了。  
确定变量的类型函数：type() , isinstance()

    >>isinstance(320,int)
    True

    // 为地板除法 取小于结果的最大整数
    >>3.0//2
    1.0
    >>10//8
    1
    ** 为幂运算
    >>3**2
    9
幂运算比他左侧的优先级高

    >>-3**2
    -9
    >>3**-2
    0.11111111 # 3**(-2) 
# 20181104
**三元操作符：**

    small=x if x<y else y;
x<y成立时，将x赋给small，否则将y给small  

**断言 assert 关键字：**  
当这个关键字后边的条件为假的时候，程序会自动崩溃，并抛出AssertionError的异常。  例如：assert 3>4  
可以用用这个关键字在程序中置入检查点，当需要确保程序中的某个条件一定为真时才能让程序正常工作，就可以使用这个关键字。  
属于对象的函数称之为方法，用点作用域（.）来表示范围进行限制。  

**列表（元素可以任意修改）list 中括号：**   
列表对象的插入方法：

    member=['ds','大家都觉得就','qwq']
    member.append('jjfjf') //在末尾添加一个元素，且只能添加一个元素
    member.extend(['sgdh','dhjdhjd']) //在末尾用一个列表扩展另一个列表 结果为['ds','大家都觉得就','qwq','sgdh','dhjdhjd']
    member.insert(1,'kfkkf') //1为位置索引值，后面是添加的元素
列表对象的删除方法：

    member.remove('ds')
    del member[1] //注意 del不是函数也不是方法 是语句
    del member //删除整个列表
    member.pop() //返回值是列表最后一个元素
    member.pop(2) //2为想删除的元素索引，返回值为对应的元素
列表分片：

    member[1：3] //得到的是原列表的拷贝，原列表并不变
    member[:3] //从0开始到2
    member[2:] //2到最后
    member[:] //列表的拷贝
列表操作符：可以进行比较；+进行拼接，+的两边的对象类型要一致，无法用这个方法进行对列表元素插入；*重复操作符；成员关系操作符 in，not in 注意这两个只能判断一层，不能对列表中列表元素进行判断，返回值是true or false。  

列表的常用BIF们：  
    
    count
    index
    reverse
    sort //默认从小到大排序
    list.sort(reverse=True) //从大到小

    list1=list2 //list1和list2都指向一个列表，一个改变，另一个也会相同变化
    list3=list1[:] //list1和list3是两个不同的列表了，虽然内容一样

**元组（元素不能修改）tuple 小括号()：**  
空元组的定义：

    temp=()
小括号并不能代表元组，逗号才是元组中重要的部分：

    temp=3,4,5 //(3,4,5) tuple
    temp=(3) //3 int
    temp=(3,) //(3,)
    temp=2*(3,) //(3,3)
    temp=2*(3) //6
元组修改可以用切片再拼接的方法。  

**字符串：**   
与元组相似，不能修改，但是有很多方法，使用频繁。  
字符串的格式化：两种表达法 位置参数和关键字参数，位置参数不用写等号，关键字参数需要写等号，如果综合位置参数和关键字参数一起使用，则位置参数要在关键字参数之前。  
注意格式化是**字符串**具有的方法，很重要。  
字符串格式化符号：查网页  

# 20181105
函数：  
函数文档：用单引号在函数体中对函数进行说明的文字，myfunction.__doc__或help(myfunction)可以得到。  
关键字参数：函数有多个参数，在调用函数时，为了防止函数的实参的顺序与形参没有对应上，可以在调用函数时将形参名作为关键字表示，顺序可以与形参表示不一致：  

    def myfunction(name,word):
        print(name+'->'+word)
    myfunction(word="哈哈哈",name="陈瑶")  
默认参数：函数中有些参数给了默认值，防止忘记给参数赋值的情况出现，导致错误。  
收集参数：参数的个数未知,在参数前加*表示，print函数就是这样 print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)，可以打印很多参数。  
python是只有函数没有过程的，即python中都是有返回值的， 没有写return语句的函数返回的是None。  
全局变量和局部变量：可以在函数内访问全局变量，但不要子啊函数内修改全局变量，因为在函数内修改全局变量，函数体内会创建一个和全局变量相同名字的局部变量，则原来的全局变量不是一个东西，无法修改原来的。用global对函数内的全局变量声明，就可以实现修改全局变量的功能。  
内嵌函数：函数支持内部再定义函数，外函数内定义的内函数只能在外函数内调用。  
闭包：闭包的最大特点是可以将父函数的变量与内部函数绑定，并返回绑定变量后的函数（也即闭包），此时即便生成闭包的环境（父函数）已经释放，闭包仍然存在。在通过Python的语言介绍一下，一个闭包就是你调用了一个函数A，这个函数A返回了一个函数B给你。这个返回的函数B就叫做闭包。你在调用函数A的时候传递的参数就是自由变量。  

    def func(name):
        def innerfun(age):
            print("name:",name,"age:",age)
        return innerfun

    bb=func("Chenyao")
    bb(22)  #>>> name:Chenyao age:22
lambda表达式：跟简洁地表达函数。

    g=lambda x:2*x
    g(10) # >>>20
    f=lambda x,y:x+y
    f(10,2) #>>>12
filter 过滤器：filter(function or None, iterable)，有function时，返回函数值为true时对应的迭代器元素，无function时，直接返回迭代器中为true或1的值。  
map 映射：map(func, *iterables)，一一返回迭代器中元素对应函数计算后的值。  

    map(lambda x:x+2,[1,2])
    list(map(lambda x:x+2,[1,2])) #>>>[3,4]

# 20181108
递归：python对递归的深度有默认设置，也可以自己设置递归的深度：

    import sys
    sys.setrecursionlimit(1000000)
input():  Read a string from standard input.  The trailing newline is stripped.  
int(input()): 将输入转化为整型。  
字典或哈希：键，值 ，映射类型 大括号，一个键值组合称之为项。  
 dict(mapping) -> new dictionary initialized from a mapping object's  (key, value) pairs

    dict1=dict((('1','a'),('2','b'),('3','c')))
    {'1': 'a', '2': 'b', '3': 'c'}
    d2=dict(hahah='2',jajaj='4')
    {'hahah': '2', 'jajaj': '4'}
    d2=dict(kdkdk2='2',2dsss='4') # SyntaxError: invalid syntax
    d2=dict('2'='2','2'='4') # SyntaxError: keyword can't be an expression  
fromkeys(iterable, value=None, /)   
Create a new dictionary with keys from iterable and values set to value.  
字典的方法
    # keys(), items(), values(), clear() 等等
字典里的排序是随机的。  

集合： 无映射关系的大括号表示的，里面的元素是唯一的，无序的，不支持索引。Build an unordered collection of unique elements.  
文件：文件打开后需要关闭。  
模块：os，os.path ：文件 目录的操作
pickle：将列表等用二进制存储。
. 表示当前目录，.. 表示上一层目录。  
异常：

    try:
        f=open('我为什么是个文件.txt')
        print(f.read())
        f.close()
    except OSError as reason:  # OSError 为异常名 reason是表示异常原因的名称，可以自己取
        print('文件出错啦T_T\n错误的原因是：'+str(reason))
try语句一旦检测到异常，后面语句就会被跳过，直接到异常处理部分。  
except OSError as reason: 也可以直接写成except：后面跟自己想写的出现异常的交互语句。  
也可以跟多个类型的异常处理except OSError as reason: 多写几个就可以
或者例如except (OSError,TypeError):  
另外一方法：  
try:
    检测范围
except Exception[as reason]:
    出现Exception后的处理代码
finally:
    无论如何都会被执行的代码  
自己引发一个异常：raise或raise OSError('出错啦')  
else语句：

    while():
           if():
                
                break
    else:

    try:
        
    except:
    
    else:  

try:的语句出现异常才会执行except后的语句，如果正常，则执行完try后执行else。另外，finally语句不管有无异常都会执行。
with 语句：不用注意要关闭文件。  

    with open('data.txt','w') as f 
        下面语句注意缩进

# 20181112
对象是由属性和方法构成的。面向对象(object oriented)的三大特征是封装，继承，多态(不同类的相同名字的方法有不同的意思)。  
self相当于C++中的this，类的第一个默认参数就是self；__init__(self,para1,para2,...)为创建类的实例时需要调用的构造函数，相当于C++中的构造函数。  
python中的伪私有：在变量名字前面加上两个下划线，则用__该变量名已经无法直接访问，可以用_类名__该变量名进行访问，所以python中 的私有可以视为伪私有。  
类的名字默认为首字母大写。  
类的继承： 子类重写父类的方法，则子类中的该方法会被覆盖，并不会改变父类的方法。

    class 子类(父类):
继承中，调用未绑定的父类方法，可以用super方法，super().__init__()，不用传入参数。  
多重继承要少用，可能会造成不可预见的bug。  
类，类对象和实例对象：类对象即为类名称，实例对象为类的实例。对类对象的属性的修改，则之后实例化的类都会作相同的改变，即相当于类被修改了；而对实例对象的修改只能修改实例对象的属性和方法，不能改变类的属性和方法。  
属性的名字和方法相同，属性会将方法覆盖。这样就需要注意属性名不要和方法名重复，所以不要试图用一个类将所有属性和方法全部包含，要多用继承和组合；另外属性命名多用名词，方法名多用动词。  
绑定：python要求所有方法 需要实例化后才能被调用。类属性和实例属性，要选择用实例属性，必须要用self传参进去，已经实例化的对象，在原对象的删除后仍然可以用。  
object是所有类的基类。

    issubclass
    isinstance
    property
    hasattr

# 20181113  
字典的键是不可变类型，不可修改，所以列表类型不能作为字典的键。  
赋值语句没有返回值，不能用于赋值。  
可以进行连续赋值，即几个变量连等进行赋值:x=y=z=1；多元赋值几个变量用逗号隔开进行赋值：x,y,z=1,3,'a string'。  
python中 type(1/2)为向下取整，整型。  
0的0次幂为1。  

构造和析构：__init__(self[,...])返回值为none；__new__(cls[,...])是生成一个类的实例化对象时首先被调用的，一般不怎么用，但当类的参数是不可改变的类型，比如字符串，则需要重写__new__方法；__del__(self)相当于析构器，只有当该类的所有实例都被删除了，才调用这个。  
python中的int，float,等都是类对象，其魔法方法都可以进行重写。  

    class Foo(object):
        def __init__(self, name):
            self.name = name
        def __str__(self):
            return 'Foo object (name: %s)' % self.name
        __repr__ = __str__  
xrange和range的区别：python3中没有xrange了，python2中xrange返回的不是列表，python3中的range也具有这个效果了。  
slice类型：切片类型  

# 20181114
属性访问：__setattr__(self,name,value):  
若self.name=value，则这个属性的赋值相当于每次都要调用__setattr__()，所以会导致递归，自己调用自己，所以最后程序会崩溃。解决方法是1.调用父类的相应的魔法方法super().__setattr__(name,value)，注意super的用法：

    class C(B):
       def meth(self, arg):
           super().meth(arg)  
2.用__dict__进行赋值：self.__dict__[name]=value  
描述符：点运算访问则用到__get__,点运算加赋值则用到__set__,还有删除运算__delete__,实现这三者中的至少一个特殊方法的类即为描述符类。  

# 20181115
__name__用来判断程序是否运行在当前模块，如果是__name__就为__main__，如果不是就返回模块的名字。  
__main__作为函数的入口，在大型工程中，`if __name__=="__main__":`表示整个工程开始运行的入口。  
pass用法：pass作为一个占位语句使用，为一个空语句，当写一个函数时，没有想好函数体语句，可以先用pass语句，否则空的函数体无法运行。  

python中区分函数和方法：  
函数是在类外定义的；  
方法是在类内定义的函数，可以认为是特殊的函数。方法有两种：类方法（第一个参数是cls），实例方法（第一个参数是self）；  
类内的方法除了我们可以自己写的方法外，还有python自动产生的魔法方法，python会在相应的情况自动调用，我们也可以重写这类方法。  
repr() 的作用是产生机器可读的输出（大部分情况下，其输出可以作为有效的Python代码），而 str() 则产生人类可读的输出。  
