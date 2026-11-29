# 第 31 章 第三方并行开发库

标准库提供线程和同步原语，第三方库则把常见模式封装成更高层的 API。先按实际需求选工具，不必为并行一开始就引入依赖。

::: tip 一句话结论
标准库给的是积木（线程、锁、管道），第三方库是用积木搭好的玩具。**先看标准库够不够用，不够再挑一个最贴近需求的库。**
:::

本章的五个库可以分成四组：

| 分组 | 库 | 解决的问题 | 标准库里最接近的东西 |
| --- | --- | --- | --- |
| 线程池 | `threadpool`、`scoped_threadpool` | 任务很多，不想每个任务都新建线程 | `thread::spawn`、`thread::scope`（每次都新建线程） |
| 锁 | `parking_lot` | 想要不带中毒、功能更多的锁 | `std::sync::{Mutex, RwLock, Condvar}` |
| 通道 | `crossbeam-channel` | 多个接收者、`select!` | `std::sync::mpsc`（只能一个接收者） |
| 数据并行 | `rayon` | 把对集合的循环自动分给多个 CPU 核 | 没有对应物 |

```mermaid
flowchart TD
    A["想让程序用上多个 CPU 核"] --> B{"任务是什么样的?"}
    B -->|"对一个集合的每个元素做同样的计算"| C["rayon：par_iter"]
    B -->|"能一分为二、递归处理"| D["rayon：join"]
    B -->|"很多互不相干的小任务"| E{"要借用局部数据吗?"}
    E -->|"要，任务不多"| F["std::thread::scope"]
    E -->|"不要"| G["threadpool，或 rayon::spawn"]
    B -->|"线程之间传消息，要多个接收者"| H["crossbeam-channel"]
    B -->|"共享状态，标准库的锁不合用"| I["parking_lot"]
```

| 需求 | 选择 |
| --- | --- |
| 让固定数量的工作线程重复处理独立任务 | `threadpool` |
| 让任务临时借用局部数据 | 优先考虑 `std::thread::scope`；已有项目也可能使用 `scoped_threadpool` |
| 想要不同语义的互斥锁和条件变量 | `parking_lot` |
| 多消费者从同一个队列竞争接收 | `crossbeam-channel` |
| 并行处理集合或拆分 CPU 密集型任务 | Rayon |

## 怎样运行本章的示例

本章示例依赖外部库，不能用单文件 `rustc` 编译。新建一个 Cargo 项目，添加依赖后运行：

```sh
cargo new pool-demo && cd pool-demo
cargo add rayon@1        # 换成各节开头给出的那条 cargo add
# 把示例代码粘贴到 src/main.rs
cargo run
```

本章全部示例已在 Rust 1.100.1、Edition 2024 下用各节标注的版本实际运行过。

::: warning 这些库都是给“算得多”的任务用的
线程池和 Rayon 适合 CPU 密集型工作（计算、压缩、图像处理）。大量“等待”型工作（网络请求、读写文件）更适合第 25 章的 `async`：等待时不占用线程。两类工作混在一起时，不要在异步任务里直接做长时间计算，也不要在 Rayon 的任务里做阻塞等待。
:::
