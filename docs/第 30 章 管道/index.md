# 第 30 章 管道

如果线程需要把一份数据交给另一个线程处理，可以用消息管道（channel），不必围绕同一个共享变量加锁。

::: tip 一句话结论
管道像一个邮筒：**一头只能投信（`Sender`），另一头只能取信（`Receiver`）**。信投进去以后就归取信的人了，投信的人不能再碰它。所以两个线程从不同时拿着同一封信，也就不需要锁。
:::

```mermaid
flowchart LR
    P1["发送线程 1<br/>tx.send(信)"] --> Q["管道里的队列<br/>先进先出"]
    P2["发送线程 2<br/>tx.clone().send(信)"] --> Q
    Q --> R["接收线程<br/>rx.recv()"]
```

最小的例子，子线程寄一封信，主线程取出来：

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (tx, rx) = mpsc::channel();
    thread::spawn(move || {
        let letter = String::from("你好");
        tx.send(letter).unwrap();
        // 这里不能再用 letter：所有权已经随信寄走了（E0382）。
    });
    assert_eq!(rx.recv().unwrap(), "你好"); // 没有信时在这里等
}
```

《Effective Go》用一句话解释这种设计：

> Do not communicate by sharing memory; instead, share memory by communicating.

也就是说，不必总用共享内存来通信；有时直接发送数据，再由接收者处理，更容易理清谁能访问这份数据。

标准库的 `std::sync::mpsc` 提供多生产者、单消费者（Multi-Producer, Single-Consumer）管道：可以克隆发送端，但接收端只有一个。消息按进入管道的顺序交付；多个发送者之间谁先入队取决于调度。

| 构造函数 | 缓冲容量 | 缓冲区满时的行为 |
| --- | --- | --- |
| `channel()` | 不设上限 | `send` 不等待接收者腾出空间 |
| `sync_channel(n)` | 固定为 `n` | `send` 等待空间；`n = 0` 时直接与接收者交接 |

三个词先说清楚：

| 词 | 意思 | 生活里的样子 |
| --- | --- | --- |
| 无界 | 队列想多长就多长 | 邮筒大得装不满，投信从不用等 |
| 有界 | 队列最多放 `n` 条 | 邮筒只能装 `n` 封，满了就得等别人取走一封 |
| 阻塞 | 当前线程停下来等，不占 CPU | 站在邮筒旁边等 |

```mermaid
flowchart TD
    A["要在线程间传消息"] --> B{"发送方会不会比接收方快很多?"}
    B -->|"不会，或消息总量有限"| C["channel()：无界"]
    B -->|"会，不想让内存越积越多"| D["sync_channel(n)：有界，满了就等"]
    D --> E{"要等对方亲手接过去吗?"}
    E -->|是| F["n = 0：会合通道"]
    E -->|否| G["n ≥ 1：留一点缓冲"]
```

这里的“异步”只描述发送端不等待空位，并不表示标准库的管道可用 `.await`；两个接收端的 `recv` 都可能阻塞当前线程。

本章两节：30.1 讲无界的 `channel()`，30.2 讲有界的 `sync_channel(n)` 和背压。需要多个接收者时，标准库的 `mpsc` 做不到，见第 31.4 节的 crossbeam。
