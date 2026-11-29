# 第 18 章 Panic

## 先打个比方：火警铃

上课时发现课桌有点歪，你会举手告诉老师，这是**普通的问题**，可以商量着解决。在 Rust 里对应 `Option` 和 `Result`。

如果闻到了烟味，没有人会举手慢慢商量，而是直接拉响**火警铃**：所有人停下手里的事，按顺序离开教室，离开时顺手关掉电源。在 Rust 里对应 **panic**。

一句话结论：**panic 表示“程序遇到了不该出现的情况，没法继续”；它不是用来处理普通错误的，也不是内存不安全**。

```rust
fn main() {
    let toys = vec!["小熊", "积木"];

    match toys.get(5) {                        // 普通的办法：问一下，有可能没有
        Some(toy) => println!("拿到 {toy}"),
        None => println!("没有第 5 件，换个办法"),
    }

    let result = std::panic::catch_unwind(|| toys[5]); // 硬要拿：拉响火警铃
    println!("硬拿的结果是 Err 吗：{}", result.is_err());
}
```

输出（中间还会有一段写到标准错误的 panic 信息）：

```text
没有第 5 件，换个办法
硬拿的结果是 Err 吗：true
```

本章几个容易混在一起的词：

| 词 | 意思 |
| --- | --- |
| `Option` / `Result` | 把“可能没有”“可能失败”写进返回值，由调用方决定怎么办 |
| panic | 当前线程放弃正在做的事 |
| unwind（展开） | panic 之后一层层退出函数，沿途运行析构函数 |
| abort（中止） | panic 之后整个进程立刻结束，不运行析构函数 |
| panic hook | panic 发生时最先被调用的函数，默认负责打印那段报错信息 |
| panic safety | 即使中途 panic，数据也不会处于会导致内存不安全的状态 |

```mermaid
flowchart TD
    P["发生 panic"] --> H["调用 panic hook<br/>（默认：打印信息和位置）"]
    H --> S{"panic 策略"}
    S -->|"unwind（多数平台默认）"| U["逐层退出函数<br/>运行沿途的析构函数"]
    S -->|"abort"| A["进程立刻结束"]
    U --> C{"遇到 catch_unwind<br/>或线程边界？"}
    C -->|"是"| R["变成一个 Err，其余代码继续"]
    C -->|"否，一直退到 main"| E["进程以失败状态退出"]
```

*图：panic 之后发生什么（文字版：先调用 hook；然后按策略展开或中止；展开途中遇到 `catch_unwind` 或线程边界就停下来，否则程序退出）。*

| 小节 | 内容 |
| --- | --- |
| [18.1 什么是 panic](./18.1%20什么是%20panic.md) | panic 的样子，以及什么时候不该用它 |
| [18.2 Panic 实现机制](./18.2%20Panic%20实现机制.md) | unwind、abort、`catch_unwind`、hook |
| [18.3 Panic Safety](./18.3%20Panic%20Safety.md) | 中途 panic 时怎样不留下危险的状态 |
| [18.4 小结](./18.4%20小结.md) | 小结 |
