如下图的场景，在 Term1 中 leader 为 Peer1，此时从客户端接收到了一个请求。在将请求 replicate 到其他的 peer 之前，发生了网络分区。此时 Peer2 由于超时没有收到心跳转变成了 candidate 发起选举，成为了 Term2 中的 leader。然后网络分区修复，Peer1 恢复与其他两个节点的通信，由于其具有最新的日志，所以成为了 Term3 的 leader，并把日志 replicate 到其他的节点上。

此时 Term1 接受的 req 其实是可以进行提交的，但是由于 figure8 中描述的情况 leader 仅能通过提交当前 Term 的日志从而间接提交一些 pending 的日志。所以**只要集群中没有新请求到来，这个 req 就不会提交**

<img width="1002" height="743" alt="截屏2025-09-29 09 44 42" src="https://github.com/user-attachments/assets/f7570ecf-b72e-4ee5-883f-7b4b1f152020" />

而 no-op 可以解决这个问题，在 leader 上任的时候发起一个 no-op 的日志，并将其 replciate 到其他节点上，由于这个 no-op 日志的任期和当前任期相同，所以可以安全提交这个 no-op 日志，从而间接提交之前任期 pending 的日志到状态机中，可以让集群快速响应客户端的请求

### FIGURE 8
Figure 8 描述的问题其实就是当前任期的 leader 去提交之前任期准备就绪的日志是会导致一些问题的。

可以考虑在 figure 8c 中 leader S1 没有接收到新的请求，而是把 logIndex=2 的日志**复制到了大多数的节点**并将其**提交（提交之前任期的日志）**。而到 figure 8d 中 S5 由于其最后一条日志的 term=3，具有**最新的日志序列**当选为当前任期的 leader，此时 leader S5 会把 logIndex=2 的日志复制给其他节点，其他节点发现日志冲突就用接收到的日志覆盖原来的日志，最后导致 logIndex=2 的日志提交了两次

<img width="504" height="566" alt="截屏2025-09-29 09 45 52" style="zoom:67%;" src="https://github.com/user-attachments/assets/8fb84153-93fd-49c0-b0c0-4a78ec14d5cf" />

这个问题其实在于 raft 的实现需要通过 **最新日志序列规则** 去保证选出来的 leader 一定具有所有已经提交的日志序列，所以不允许当前任期的 leader 直接提交之前任期已经就绪的日志。而 no-op 操作在 leader 刚上任的时候往日志序列中 append 一条当前任期的日志，就能避免上面描述的 leader S5 成为 leader 并覆盖已提交日志的问题