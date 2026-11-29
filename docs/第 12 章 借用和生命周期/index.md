# 第 12 章 借用和生命周期

## 先打个比方：借书

上一章说每件东西只有一个主人。可是如果每次用一下都要“送”给别人，那也太麻烦了。更常见的做法是**借**：书还是图书馆的，你拿借书证借来看，看完就还。

本章只回答三个问题：

```mermaid
flowchart LR
    A["① 主人在哪？<br/>值由谁拥有，活到什么时候"] --> B["② 借到哪？<br/>&amp; 只看，&amp;mut 可改<br/>借条到最后一次使用为止"]
    B --> C["③ 借条能带出去吗？<br/>函数返回引用时<br/>用生命周期标记说明来源"]
```

*图：本章路线（文字版：先看主人，再看借到哪里，最后看返回借条时怎样标注）。*

最短的例子：

```rust
fn count_pages(book: &String) -> usize { // 借来数一数，不拿走
    book.len()
}

fn main() {
    let book = String::from("小王子");
    let n = count_pages(&book);          // 借出去
    println!("{book} 占 {n} 个字节");     // 书还在自己手里
}
```

输出：

```text
小王子 占 9 个字节
```

| 小节 | 回答的问题 |
| --- | --- |
| [12.1 生命周期](./12.1%20生命周期.md) | 作用域、值的存活、借用的范围，三者有什么不同 |
| [12.2 借用](./12.2%20借用.md) | `&` 和 `&mut` 各能做什么 |
| [12.3 借用规则](./12.3%20借用规则.md) | 什么时候编译器会说“不行” |
| [12.4 生命周期标记](./12.4%20生命周期标记.md) | `'a` 是什么，`'static` 是什么 |
| [12.5 省略生命周期标记](./12.5%20省略生命周期标记.md) | 为什么大多数时候不用写 `'a` |


## 进阶参考资料

下面几篇适合读完本章以后再看：

- [理解 Rust 中的生命周期](https://www.google.com/search?q=understanding-lifetimes-in-rust&oq=understanding-lifetimes-in-rust)
- [图解 Rust 所有权与生命周期](https://www.yuque.com/chaosbot/rust_magazine_2021/ggg6yk)
- [Rust 生命周期的常见误区](https://github.com/pretzelhammer/rust-blog/blob/master/posts/translations/zh-hans/common-rust-lifetime-misconceptions.md)
