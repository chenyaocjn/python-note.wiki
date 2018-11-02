python笔记
==========
# 20181021 
## 格式符  
%r：输出任意字符，布尔型的数据也可以，repr()输出，除了对象内容，还展示出对象的数据类型信息，很好地用于debug。  
%d：整数  
%s：字符，用于向用户显示输出的。  

## 代码：

    print("He is %r inches tall." % 35)  
    print("He is %s eyes."% 'brown')  
## 浮点数四舍五入  

    round

## 注意事项  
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
