# 数据类型

## 基本数据类型

Java 有 8 种基本数据类型。

| 数据类型    | 含义    | 示例         |
| ------- | ----- | ---------- |
| int     | 整数    | 20         |
| long    | 长整数   | 100000L    |
| double  | 双精度小数 | 173.5      |
| float   | 单精度小数 | 3.14f      |
| char    | 单个字符  | 'A'        |
| boolean | 布尔值   | true、false |
| byte    | 小整数   | 100        |
| short   | 短整数   | 1000       |

## 特殊数据类型

### 类

类可以理解为具有公共特征的模板，类具有属性、方法

**例如：** 定义一个学生类，有名字、年龄、成绩，还有两个方法学习、自我介绍

``` java
public class Student {

    // 学生的属性
    String name;
    int age;
    double score;

    // 学生的方法
    void study() {
        System.out.println("学生正在学习");
    }

    void introduce() {
        System.out.println("我的名字是：" + name);
    }
}
```

#### 方法

方法就是定义在类里面，用于完成某种功能的一段代码。

``` java
返回值类型 方法名称(参数) {
    // 方法执行的代码
}
```

### 对象

**类是抽象的模板，对象是根据模板创建出来的具体实例。**

**例如：**

``` java
Student s1 = new Student();
Student s2 = new Student();
```

| 部分        | 含义         |
| --------- | ---------- |
| Student   | 对象的类型，也就是类 |
| s1、s2     | 引用变量的名称    |
| new       | 创建对象的关键字   |
| Student() | 调用构造方法     |

> **注意：** 对象在内存中是怎么工作的？

**栈和堆：** 栈中存的是数据的引用，也就是堆内存的地址

1. `new Student()` 创建对象。
    
2. 对象实例通常分配在堆内存中。
    
3. 局部变量 s1 保存指向对象的引用。
    
4. 通过 s1 就可以访问对象的属性和方法。

# 运算符

## 算数运算符

| 运算符 | 含义  | 示例     | 结果  |
| --- | --- | ------ | --- |
| +   | 加法  | 10 + 5 | 15  |
| -   | 减法  | 10 - 5 | 5   |
| *   | 乘法  | 10 * 5 | 50  |
| /   | 除法  | 10 / 5 | 2   |
| %   | 取余  | 10 % 3 | 1   |

> **注意：**

``` java
System.out.println(10 / 3);
```

结果是：

```
3
```

因为两个操作数都是整数，结果也是整数。

如果想得到小数：

``` java
System.out.println(10.0 / 3);
```

结果：

``` java
3.3333333333333335
```

## **比较运算符**

比较运算符用于判断两个值之间的关系。

|运算符|含义|
|---|---|
|==|是否相等|
|!=|是否不相等|
|>|是否大于|
|<|是否小于|
|>=|是否大于等于|

## **逻辑运算符**

| 运算符  | 含义  |
| ---- | --- |
| &&   | 并且  |
| \|\| | 或者  |
| !    | 取反  |

# 构造方法与封装

## 构造方法

构造方法（Constructor）是一种特殊的方法，主要用于创建对象时初始化对象的属性。

> **构造方法的特点**

| 对比   | 构造方法    | 普通方法         |
| ---- | ------- | ------------ |
| 名称   | 必须与类名相同 | 可以自定义        |
| 返回值  | 没有返回值类型 | 可以有返回值或 void |
| 调用方式 | 创建对象时调用 | 通过对象或其他方式调用  |
| 主要作用 | 初始化对象   | 实现具体功能       |

> **例如：**

``` java
public class Student {

    String name;
    int age;

    // 构造方法
    Student() {
        name = "张三";
        age = 20;
    }
}

// 实例化类
public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        System.out.println(s1.name);
        System.out.println(s1.age);
    }
}
```

### **无参构造方法**

无参构造方法就是没有参数的构造方法。

``` java
public class Student {

    String name;
    int age;

    public Student() {
        name = "未知";
        age = 0;
    }
}
```

### **有参构造方法**

有参构造方法就是在创建对象时，可以通过参数传入初始值。

``` java
public class Student {

    String name;
    int age;

    public Student(String n, int a) {

        name = n;
        age = a;

    }
}

// 创建对象
Student s1 = new Student("张三", 20);
Student s2 = new Student("李四", 21);
```

### **构造方法重载**

``` java
public class Student {

    String name;
    int age;

    // 无参构造方法
    public Student() {
        name = "未知";
        age = 0;
    }

    // 有参构造方法
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

两个构造方法都可以使用。

JVM 会根据你传入的参数数量和类型，选择对应的构造方法。

### 默认构造方法

如果你没有定义任何构造方法，Java 编译器会自动提供一个无参构造方法。

## this 关键字

`this` 表示当前对象的引用，用 this 来明确访问当前对象的属性

### **this()**

> **this()：调用其他构造方法**

``` java
public class Student {

    String name;
    int age;

    public Student() {
        this("未知", 0);
    }

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

``` java
this("未知", 0);
```

表示调用当前类中的另一个有参构造方法。

> **注意：**

`this()` 必须是构造方法中的第一条语句。

## 封装

**封装就是将对象的属性和方法组织在一起，同时控制外部代码访问对象内部数据的方式。**

> 为什么有封装？

用于统一校验和处理数据，这样就可以保护对象内部数据的合理性。

例如：

- 不允许外部随意修改账户余额。
    
- 需要通过指定的方法存款。
    
- 需要通过指定的方法取款。
    
- 取款前检查账户是否被冻结。
    
- 取款前检查余额是否足够。

### 修饰符

|修饰符|同一个类|同包|子类（不同包）|其他包|
|---|---|---|---|---|
|private|可以|不可以|不可以|不可以|
|默认（无修饰符）|可以|可以|不可以|不可以|
|protected|可以|可以|可以|不可以|
|public|可以|可以|可以|可以|

使用 private 修饰属性后，其他类不能直接访问这个属性，只能当前类可以访问。
## **getter 和 setter**

### getter

用于获取属性值

``` java
public class Student {

    private String name;

    public String getName() {
        return name;
    }
}
```

### setter

用于修改属性值

``` java
public class Student {

    private String name;

    public void setName(String name) {
        this.name = name;
    }
}
```

# **继承、抽象类与多态**

## 继承

**一个类可以继承另一个类的属性和方法，从而复用父类的代码。**

Java 使用 `extends` 关键字实现继承。

``` java
public class 子类 extends 父类 {

}
```

### 方法重写

继承除了可以复用父类属性和方法，还有一个重要功能：**子类可以重新实现父类的方法。**

父类 Person：

``` java
public class Person {

    public void introduce() {
        System.out.println("我是一个人");
    }
}
```

子类 Student：

``` java
public class Student extends Person {

    @Override
    public void introduce() {
        System.out.println("我是一个学生");
    }
}
```

子类 Teacher：

``` java
public class Teacher extends Person {

    @Override
    public void introduce() {
        System.out.println("我是一名老师");
    }
}
```

Main.java：

``` java
public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        Teacher t1 = new Teacher();

        s1.introduce();

        t1.introduce();
    }
}

// 输出：
// 我是一个学生
// 我是一名老师
```

### **super 关键字**

`super` 表示当前对象的父类部分，可以用于访问父类中可访问的成员。

```java

// 父类
public class Person {

    protected String name;

    public Person(String name) {
        this.name = name;

        System.out.println("Person 构造方法执行");
    }
}

// 子类
public class Student extends Person {

    private int studentId;

    public Student(String name, int studentId) {

        super(name);

        this.studentId = studentId;

        System.out.println("Student 构造方法执行");
    }
}

// 输出
// Person 构造方法执行
// Student 构造方法执行
```

> **注意：**

如果没有显式写 `super()`，编译器通常会尝试在子类构造方法第一行插入无参 `super()`。

因此，如果父类没有无参构造方法，子类就必须显式调用一个合适的父类构造方法。

## 抽象类

使用 `abstract` 修饰的类就是抽象类，父类不具体实现，由子类决定怎么实现

抽象类不能直接创建对象；抽象类可以有普通方法

### 抽象方法

抽象方法就是只有方法声明，没有方法体的方法

``` java
public abstract void work();
```

## 多态

### 向上转型

``` java
Person p1 = new Student("张三");
Person p2 = new Teacher("王老师");
```

Person 是父类，为什么可以用 Person 类型的变量接收 Student 和 Teacher 对象？

因为 Student 和 Teacher 都是 Person 的子类。

这叫作**向上转型（Upcasting）**。

**调用：** 调用的是子类重写过后的方法

``` java
p1.work();
p2.work();

// 输出
// 正在学习 Java
// 正在讲授 Java
```

> **多态的核心：父类引用指向子类对象，调用被重写的方法时，实际执行哪个方法取决于对象的真实类型。**

其实赋值的是地址，指向堆内存中具体的示例对象





