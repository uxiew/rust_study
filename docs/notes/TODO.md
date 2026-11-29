# TODO：还没写、还没核对的选题

::: warning 这一页是草稿箱
这里的内容**都没有经过本书核验**：上半部分是打算以后写的选题，下半部分是随手收藏的外部链接。链接可能已经失效，文章内容可能已经过时。学习请以正文各章和官方文档为准。
:::

## 待验证的选题

每个选题写成正文之前，都要先对照当前稳定版（Rust 1.100.1）的官方资料核对一遍。

| 选题 | 状态 | 写之前要核对的官方来源 |
| --- | --- | --- |
| Rust 与 C/C++ 互操作 | C 的部分已写成[第 34 章](../第%2034%20章%20FFI/index.md)；C++ 待写 | [Reference：外部块](https://doc.rust-lang.org/1.100.1/reference/items/external-blocks.html) |
| Rust 与 Node / Dart / Flutter / TypeScript | 待写；全部依赖第三方绑定工具 | 各工具自己的文档（非官方） |
| Rust 与前端 | 待写 | — |
| Rust 的 Web / WebAssembly 开发 | 待写 | [rustc book：平台支持](https://doc.rust-lang.org/1.100.1/rustc/platform-support.html) |
| Rust workspaces | 已写入 [32.2 项目配置](../第%2032%20章%20项目和模块（第五部分%20实用设施）/32.2%20项目配置.md) | [Cargo book：Workspaces](https://doc.rust-lang.org/1.100.1/cargo/reference/workspaces.html) |
| Rust 优化 | 体积部分见 [Hello World 二进制文件巨大之谜](./Hello%20World%20二进制文件巨大之谜.md)；速度待写 | [Cargo book：Profiles](https://doc.rust-lang.org/1.100.1/cargo/reference/profiles.html) |

## 资料分类

### 官方来源（写正文时以这些为准）

- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [The Rust Reference](https://doc.rust-lang.org/1.100.1/reference/)
- [标准库文档](https://doc.rust-lang.org/1.100.1/std/)
- [Cargo book](https://doc.rust-lang.org/1.100.1/cargo/)
- [Edition Guide](https://doc.rust-lang.org/edition-guide/)
- [各版本发布说明](https://doc.rust-lang.org/1.100.1/releases.html)

### 非官方来源（只作线索，需要核对）

第三方互操作工具：

- [dtolnay/cxx](https://github.com/dtolnay/cxx): Safe interop between Rust and C++（第三方 crate）

以下是收藏的博客、文章和工具链接，未逐条检查是否仍可访问：

#### Rust

- [A half-hour to learn Rust](https://fasterthanli.me/articles/a-half-hour-to-learn-rust)

- [purewhite](https://www.purewhite.io/categories/rust/)

- [lifetimes](https://learning-rust.github.io/docs/lifetimes/)

- [如何使用 Rust 宏](https://mp.weixin.qq.com/s/V6QUMPgdijsUVilCo66zpg)

- [神奇的考拉](https://www.jianshu.com/u/f5f514c417e6)

- [过程宏:解析自定义语法](https://blog.turbo.fish/proc-macro-parsing/)

- [godme 的博客](https://learnku.com/blog/godme?page=1)

- [山 顽石](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzkxMjIxMTQwNw==&action=getalbum&album_id=1813287845541756931&scene=173&from_msgid=2247484235&from_itemidx=1&count=3&nolastread=1#wechat_redirect)

- [vscode-docsearch](https://marketplace.visualstudio.com/items?itemName=brpaz.vscode-docsearch)

- [Rust to Assembly: Understanding the Inner Workings of Rust](https://eventhelix.com/rust/)

- [Rust-container-cheat-sheet.pdf](extension://oikmahiipjniocckomdccmplodldodja/pdf-viewer/web/viewer.html?file=https%3A%2F%2Fjohnbsmith.github.io%2FInformatik%2FRust%2FDateien%2FRust-container-cheat-sheet.pdf#=&zoom=140)

- [Tour of a HTTP request in Rust](https://rustwebdevelopment.com/blog/tour-http/)

- [Practica.js](https://practica.dev/)

- [phaiax/rust-cheatsheet](https://phaiax.github.io/rust-cheatsheet/)

- [rust-analyzer](https://ferrous-systems.com/blog/tags/rust-analyzer/)

- [csdn-liberg](https://blog.csdn.net/linysuccess?type=lately)

- [14.智能指针](https://www.cnblogs.com/ColoFly/p/17083382.html#_caption_0)

- [rust tips](https://whiztal.io/rust-tips-rc-box-arc-cell-refcell-mutex/)

- [rust语言基础学习](https://blog.frognew.com/tags/rust/page/2.html)

- <https://annotate.code-reading.org/#/>

#### 前端（与 Rust 无直接关系）

- [An overview of Node.js: architecture, APIs, event loop, concurrency](https://2ality.com/2022/09/nodejs-overview.html)

- [Best practices for creating a modern npm package with security in mind](https://snyk.io/blog/best-practices-create-modern-npm-package/)

## Rust 代码审查者 Review Checklist

（这是一份经验性的清单，不是官方规范。）

作为 Rust 代码审查者，需要有一份 Checklist 来指导自己的日常审查工作：

- 是否遵循 Rust 通用编码规范 √
- 代码组织结构是否合理 √
- 代码抽象架构是否合理，是否具有扩展性 √
- 代码封装性是否合理 √
- 错误处理是否完备统一合理 √
- 是否遵循 Unsafe Rust 安全抽象实践 √
- 代码单元测试是否达到指定覆盖率 √
  - 以及特别指定必要测试：性能测试 和 模糊测试
- 文档注释和普通注释是否完整和合理 √
- 代码优化 ：
  - 是否存在肉眼可见的性能优化问题 √
  - 编译文件大小是否需要优化 √
  - 代码中是否包含重复代码 √

欢迎大家补充。
