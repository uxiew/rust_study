# Hello World 二进制文件巨大之谜

::: tip 一句话结论
“Hello, world!” 只有一行，可执行文件却有几百 KB 甚至几 MB——因为它像一只**装好了全套野餐用品的背包**：标准库里用到的代码、出错时打印信息的代码、调试用的地图（调试信息）都一起装了进去。默认的 `cargo build` 是为了**方便调试**，不是为了小。
:::

## 先量一量

别猜，先测量。新建一个项目，分别用两种方式构建，再看文件大小：

```sh
cargo new hello && cd hello
cargo build                # 调试构建，产物在 target/debug/
cargo build --release      # 发布构建，产物在 target/release/
ls -l target/debug/hello target/release/hello   # Windows 上是 hello.exe，可用 dir 查看
```

本书在 Rust 1.100.1、`x86_64-unknown-linux-gnu` 上实测的结果：

| 构建方式 | 大小 | 相当于 |
| --- | --- | --- |
| `cargo build`（debug） | 4,500,856 字节 | 约 4.3 MiB |
| `cargo build --release` | 444,984 字节 | 约 435 KiB |
| `--release` 加上文末的体积优化配置 | 281,920 字节 | 约 275 KiB |

::: warning 你的数字会不一样
文件大小取决于**工具链版本、目标平台、链接器和系统库**。换一个 Rust 版本、换到 macOS 或 Windows，数字都会变。上表只说明“大概差多少”，请以你自己机器上的测量为准。
:::

## 大的部分是什么

```mermaid
flowchart LR
    subgraph bin["可执行文件里装了什么"]
        yours["你的代码<br/>（很小）"]
        stdlib["用到的标准库代码<br/>格式化、输出、内存分配……"]
        panic["panic 处理和栈展开"]
        sym["符号表和调试信息<br/>（debug 构建里最占地方）"]
    end
    release["--release：优化，默认不带调试信息"] -.->|"缩小"| sym
    strip["strip = true：去掉符号"] -.->|"缩小"| sym
    abort["panic = abort：不做栈展开"] -.->|"缩小"| panic
    lto["lto 加 opt-level = z：整体优化、按体积优化"] -.->|"缩小"| stdlib
```

- **标准库是静态链接的**：默认情况下，Rust 把用到的标准库代码直接放进你的可执行文件，而不是像 C 的 `printf` 那样在运行时去找系统里共享的 libc。好处是拷到另一台同类机器上就能跑。
- **`println!` 并不简单**：它背后是一整套格式化机制，以及给标准输出加锁、处理写入失败的代码。
- **调试信息**：调试构建里记录了“这段机器码对应源码哪一行”，供调试器使用（见 [Rust 调试](./Rust%20Debug.md)），它占了调试构建的大头。

想知道具体是谁占了空间，可以用外部工具 `cargo-bloat`（第三方，需另行安装）按函数或 crate 列出体积。

## 如何优化编译大小呢？

- 发布模式：`cargo build --release` 默认启用优化且不生成调试信息，但不会默认剥离符号。二进制大小取决于优化方式和链接结果；可用下面的 `strip` 配置进一步缩减。

- 去除标准库：对于某些特定应用，如嵌入式系统编程，你可能不需要整个标准库。在这种情况下，你可以考虑使用`#![no_std]`属性来禁用标准库。

- 使用 strip 命令：strip 是一个可以移除二进制文件中符号信息的工具，进一步减小文件大小。

- 其他优化工具和策略：例如，使用 upx 可以进一步压缩生成的二进制文件。还有其他的 Cargo 插件和工具，如 cargo-bloat，可以帮助你识别和减小二进制文件大小。

社区也有人总结了如何优化编译文件大小：[min-sized-rust](https://github.com/johnthagen/min-sized-rust)

其中也提供了一些优化配置：

| 配置 | 作用 | 代价 |
| --- | --- | --- |
| `opt-level = "z"` | 优化目标从“快”改成“小” | 运行可能变慢 |
| `lto = true` | 链接时跨 crate 整体优化，删掉更多没用到的代码 | 编译明显变慢 |
| `codegen-units = 1` | 整个 crate 作为一个单元优化 | 编译变慢 |
| `panic = "abort"` | panic 时直接终止，不做栈展开 | `catch_unwind` 接不住 panic，析构函数不再运行 |
| `strip = true` | 去掉符号和调试信息 | 崩溃时的调用栈不再有函数名 |

```toml
[package]
name = "min-sized-rust"
version = "0.1.0"
authors = ["johnthagen <johnthagen@gmail.com>"]
license-file = "LICENSE.txt"

[dependencies]

[profile.release]
opt-level = "z"     # Optimize for size.
lto = true          # Enable Link Time Optimization
codegen-units = 1   # Reduce number of codegen units to increase optimizations.
panic = "abort"     # Abort on panic
strip = true        # Automatically strip symbols from the binary.
```

这些都是**取舍**，不是白拿的好处。普通的桌面或服务器程序，几百 KB 通常不值得操心；嵌入式设备、WebAssembly 这类对体积敏感的场合才值得逐项打开，并且每改一项都重新测量一次。`[profile]` 的写法见 [32.2 项目配置](../第%2032%20章%20项目和模块（第五部分%20实用设施）/32.2%20项目配置.md)。

## 参考

- [Cargo book：Profiles](https://doc.rust-lang.org/1.100.1/cargo/reference/profiles.html)
- [min-sized-rust](https://github.com/johnthagen/min-sized-rust)（社区维护）
- [【Rust 漫画】揭开 Hello World 二进制文件巨大之谜](https://mp.weixin.qq.com/s/SsNzf9_8MyyP4oeHsZrauQ)（非官方文章）
