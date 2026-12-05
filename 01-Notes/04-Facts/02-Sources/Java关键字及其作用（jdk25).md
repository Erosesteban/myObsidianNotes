---
tags:
  - Facts
创建时间: 2026-05-19T12:33:00
---

# 核心作用
java开发控制
# 核心内容
## 特点
1. **数量稳定**：严格关键字仍为 **50** 个，自 Java 5（引入 `enum`, `assert`）以来未增减。
2. **全小写**：所有关键字均为小写。
3. **标识符禁令**：50 个严格关键字 + `goto`/`const` + `true`/`false`/`null` 均**不能**用作类名、方法名、变量名。
4. **上下文关键字灵活**：`var`, `record`, `sealed`, `yield`, `when` 等可在非特定语境下作为标识符（如 `int var = 1;` 合法，但不推荐）。
5. **无新严格关键字**：JDK 17–25 的新特性（虚拟线程、模式匹配、密封类等）均未引入新的严格关键字，以保持向后兼容性。
## 关键字
### 严格关键字（50 个）
#### 1. 访问控制与类结构

| 关键字          | 作用      | 例子                                 |
| ------------ | ------- | ---------------------------------- |
| `public`     | 公开访问    | `public class App {}`              |
| `protected`  | 子类/包内访问 | `protected void init() {}`         |
| `private`    | 仅类内访问   | `private int id;`                  |
| `class`      | 定义类     | `class User {}`                    |
| `interface`  | 定义接口    | `interface Repo {}`                |
| `enum`       | 定义枚举    | `enum Status { ON, OFF }`          |
| `extends`    | 继承类/接口  | `class Dog extends Animal {}`      |
| `implements` | 实现接口    | `class Cat implements Runnable {}` |
| `package`    | 声明包     | `package com.example;`             |
| `import`     | 导入类型    | `import java.util.*;`              |

#### 2. 修饰符（Modifiers）

|关键字|作用|例子|
|---|---|---|
|`static`|静态成员（属类）|`static int count;`|
|`final`|不可变/终态|`final double PI = 3.14;`|
|`abstract`|抽象类/方法|`abstract void draw();`|
|`synchronized`|线程同步锁|`synchronized void update() {}`|
|`volatile`|内存可见性|`volatile boolean ready;`|
|`transient`|序列化忽略|`transient String cache;`|
|`native`|本地方法（JNI）|`native void render();`|
|`strictfp`|严格浮点计算|`strictfp double calc() {}`|

#### 3. 流程控制

|关键字|作用|例子|
|---|---|---|
|`if` / `else`|条件分支|`if (x > 0) {} else {}`|
|`switch`|多分支选择|`switch (day) { ... }`|
|`case`|switch 分支标签|`case 1: break;`|
|`default`|默认分支|`default: break;`|
|`for`|循环|`for (int i=0; i<10; i++) {}`|
|`while`|当型循环|`while (running) {}`|
|`do`|直到型循环|`do { ... } while (x > 0);`|
|`break`|跳出循环/switch|`break;`|
|`continue`|跳过本次循环|`continue;`|
|`return`|返回结果|`return true;`|
|`throw`|抛出异常对象|`throw new RuntimeException();`|
|`throws`|声明异常|`void read() throws IOException {}`|
|`try`|尝试执行|`try { ... }`|
|`catch`|捕获异常|`catch (Exception e) {}`|
|`finally`|最终执行块|`finally { close(); }`|
|`assert`|断言调试|`assert x != null;`|

#### 4. 类型与值

|关键字|作用|例子|
|---|---|---|
|`void`|无返回值|`void print() {}`|
|`boolean`|布尔类型|`boolean flag = true;`|
|`byte`|8位整数|`byte b = 1;`|
|`short`|16位整数|`short s = 100;`|
|`int`|32位整数|`int i = 1000;`|
|`long`|64位整数|`long l = 100000L;`|
|`float`|单精度浮点|`float f = 1.0f;`|
|`double`|双精度浮点|`double d = 1.0;`|
|`char`|字符类型|`char c = 'A';`|
|`instanceof`|类型检查|`if (obj instanceof String)`|
|`new`|创建对象|`new ArrayList<>();`|
|`this`|当前实例|`this.name = name;`|
|`super`|父类引用|`super.toString();`|

#### 5. 保留字（Unused Reserved Words）
当前未使用，但禁止作为标识符，为未来预留。

| 关键字     | 作用      | 例子  |
| ------- | ------- | --- |
| `goto`  | 保留（不使用） | 不可用 |
| `const` | 保留（不使用） | 不可用 |

---

### 上下文敏感关键字（Contextual Keywords）

> **特点**：仅在特定语法结构中有关键字含义，其他位置可作为标识符使用。**JDK 25 中这些仍不是严格关键字**。

| 关键字          | 引入版本                                  | 作用            | 例子                                                 |
| ------------ | ------------------------------------- | ------------- | -------------------------------------------------- |
| `var`        | Java 10                               | 局部变量类型推断      | `var list = new ArrayList<String>();`              |
| `yield`      | Java 13 (Switch Expressions)          | switch 表达式返回值 | `int result = switch (x) { case 1 -> yield 10; };` |
| `record`     | Java 16                               | 定义记录类（数据载体）   | `record Point(int x, int y) {}`                    |
| `sealed`     | Java 17                               | 密封类（限制继承）     | `sealed class Shape permits Circle, Square {}`     |
| `permits`    | Java 17                               | 指定密封类的子类      | `sealed class A permits B {}`                      |
| `non-sealed` | Java 17                               | 允许密封类被非密封子类继承 | `non-sealed class B extends A {}`                  |
| `when`       | Java 21 (Pattern Matching for switch) | switch 模式匹配守卫 | `case String s when s.length() > 0 -> ...`         |

> **注意**：`when` 在 JDK 21+ 的 switch 模式匹配中是上下文关键字。

---

### 字面量（Literals，非关键字但受限）

> **特点**：不是关键字，但不能用作标识符。

|字面量|作用|例子|
|---|---|---|
|`true`|布尔真|`boolean b = true;`|
|`false`|布尔假|`boolean b = false;`|
|`null`|空引用|`String s = null;`|
# 避坑


# 关联
[[Java是基于虚拟机实现跨平台运行的面向对象语言]]：java语言