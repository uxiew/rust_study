# 第 8 章 深入类型系统

Rust 的类型系统实际上是一种代数类型系统（Algebraic data type）。它在数学上是有严格定义的，非常严谨的一套理论。本章试图用一种比较通俗的语言，简单地解释一下什么是代数类型系统，我们应该如何理解它，以及它给 Rust 带来了哪些优势。

::: tip 本章一句话
类型就是“这个盒子里**可能**装着哪些东西”的清单。把类型拼起来只有两种拼法：**又有……又有**（一份套餐里有菜也有饭）和**要么……要么**（饮料只能二选一）。
:::

```mermaid
flowchart LR
    subgraph AND["又有…又有：struct / 元组"]
        A1["菜"] --- A2["饭"]
    end
    subgraph OR["要么…要么：enum"]
        B1["牛奶"] -.-|"二选一"| B2["果汁"]
    end
    AND --> R1["可能的搭配数 = 相乘"]
    OR --> R2["可能的选择数 = 相加"]
```

```rust
#[derive(Debug)]
enum Drink { Milk, Juice }               // 要么牛奶，要么果汁：2 种

#[derive(Debug)]
struct Meal { spicy: bool, drink: Drink } // 又有辣不辣，又有饮料：2 × 2 = 4 种

fn main() {
    let meal = Meal { spicy: false, drink: Drink::Juice };
    println!("{meal:?} {:?}", Drink::Milk);
}
```

| 小节 | 讲什么 | 难度 |
| --- | --- | --- |
| [8.1 代数类型系统](./8.1%20代数类型系统.md) | 数一数一个类型有多少种可能的值 | 主线 |
| [8.2 Never Type](./8.2%20Never%20Type.md) | 一种可能都没有的类型 `!` | 进阶 |
| [8.3 再谈 Option 类型](./8.3%20再谈%20Option%20类型.md) | 用“要么有、要么没有”取代空指针 | 主线 |
