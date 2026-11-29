# Rust 与 AI：外部文章收集

::: warning 阅读前请注意
- 这一页**只是链接收集**，不是本书核验过的教程。链接整理于 2023–2024 年前后，文章反映的是作者当时的看法。
- AI 相关的工具和库变化很快。文中提到的“最新”“最快”“已支持”等说法很可能已经过时，本书**不对其现状下结论**。
- 想了解某个库现在的状态，请直接看它的仓库、[crates.io](https://crates.io/) 页面和 [docs.rs](https://docs.rs/) 文档。
:::

## 怎样读这类文章

把它们当成报纸，而不是课本：

| 读到这样的内容 | 应该怎么对待 |
| --- | --- |
| 语言特性、标准库 API | 回到[官方文档](https://doc.rust-lang.org/stable/)和本书对应章节核对 |
| 某个第三方库“已经可以……” | 查该库当前版本的文档和更新日期 |
| 性能对比的数字 | 只在作者当时的机器、版本和测试方法下成立 |
| 用 AI 生成或转换出来的 Rust 代码 | 一定要自己编译、测试；AI 可能写出已经过时或根本不存在的 API |

最后一条值得多说一句：让 AI 帮忙写 Rust 时，编译器是最可靠的裁判。把 [35.3 读懂警告](../第%2035%20章%20文档和测试/35.3%20读懂警告.md) 里的三步读法用在 AI 给出的代码上，同样有效。

## GPT

以下为非官方的中文公众号文章：

- [ChatGPT（文章合集）](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MjM5MzI5ODA4NQ==&action=getalbum&album_id=2798128298148233216&scene=173)
- [使用 ChatGPT-4 轻松转换 Go 代码为 Rust](https://mp.weixin.qq.com/s/vR7VZu-H_UBTri9Pb6UV2g)

## 参考

以下同为非官方的中文公众号文章：

- [Rust 与 AI | 动态两则](https://mp.weixin.qq.com/s/VjCKVLPnxoBmZYqAhsxqUQ)
- [大模型时代的系统语言：Rust vs Mojo](https://mp.weixin.qq.com/s/akrZ_zR7ShPQKn10tTpHyw)
- [【三万言】今年 Rust 语言出圈了！下一代系统语言 Rust 前沿报告](https://mp.weixin.qq.com/s/C-iqTfOBl-dVVrlssavKAA)
