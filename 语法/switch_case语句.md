
**1. 简介**
C++ 中的 switch-case 是一种多分支选择结构，用于根据一个表达式的值在多个备选路径中选择执行路径。它常用于替代大量的 if-else if 判断，尤其当判断条件是离散常量值时。


**2. 基本用法**

```cpp
switch (表达式)
{
case 常量表达式1:
    语句块1;
    break;

case 常量表达式2:
    语句块2;
    break;

...

default:
    默认语句块;
}
```

执行流程:
- 计算 switch(表达式) 的值
- 与各个 case 后的常量进行比较
- 找到匹配的 case 后：
   - 从该位置开始执行
   - 直到遇到 break 或 switch 结束
  
- 如果没有匹配项; 执行 default（若存在）


**3. break 作用**

- 👉 跳出 switch 结构
- 👉 防止"贯穿执行（fall-through）"

```cpp
int x = 2;
switch (x)
{
case 1:
    cout << "1";
case 2:
    cout << "2";
case 3:
    cout << "3";
}
```
输出结果是 `23`


**4. 可以使用贯穿 fall-through**

```cpp
switch (x)
{
case 1:
case 2:
case 3:
    cout << "1~3";
    break;

default:
    cout << "Other";
}

```

上面代码等价于`if (x == 1 || x == 2 || x == 3)`