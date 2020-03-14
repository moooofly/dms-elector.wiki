# dms 整体架构

![dms 架构图](https://user-images.githubusercontent.com/7439290/69144856-4182f700-0b07-11ea-89f5-2c1ff582fb4d.png)


# dms-elector

## 配置文件

配置说明：

- [global] 全局配置
    - role service 相关配置：提供 role 查询服务给其他 dms 组件
        - `local-tcp-request-server-host` 提供 tcp socket 监听
        - `local-unix-request-server-path` 提供 unix socket 监听
    - `persistence-file-path` 提供本地 elector 状态信息查询
    - `mode` 用于设置 elector 的工作模式（single-point/master-slave/cluster）
- [single-point] 和 [master-slave] 和 [cluster] 模式配置（哪种配置被使用取决于 `mode` 设置）
    - [single-point] 用于配置单点模式；该模式下当前无需任何额外设置，elector 仅提供 role service 服务
    - [master-slave] 用于配置主从模式；该模式需要设置
        - `local-elector-server-host` 指定“主从选举”所需的本地监听地址
        - `remote-elector-server-host` 指定“主从选举”所需的远端监听地址
        - `retry-period` 断链重连时间
        - `ping-period` 心跳探测时间
        - `leader-timeout` 判定 leader 失活的超时时间
    - [cluster] 用于配置集群模式（该模式暂时不要使用）
        - `zookeeper-cluster-host` 设置 zk 集群地址
        - `zookeeper-leader-dir`
        - `protection-period`


> ref: https://github.com/moooofly/dms-elector/blob/master/conf/elector.ini

```
# This is an example of elector's config file

[global]

# role service listen address
local-tcp-request-server-host = 0.0.0.0:8355
local-unix-request-server-path = /tmp/dms.elector.sock

# state file path, full path is recommended
persistence-file-path = /opt/data/dms/elector.pers

log-file = /opt/log/dms/elector.log
log-level = debug


# Mode for elector, there are three choices:
# 1) [single-point] mode, which only need config at this section
# 2) [master-slave] mode, need more configs in MASTER-SLAVE section
# 3) [cluster] mode, need more configs in CLUSTER section
mode = single-point

# ----

[single-point]

# ----

[master-slave]

# Local elector server host
local-elector-server-host = 0.0.0.0:8394

# Remote elector server host
remote-elector-server-host = 11.11.11.12:8395

# Period of re-connecting after disconnection, default to 3
retry-period = 3

# Period of PING the other side as a leader, default to 2
ping-period = 2

# Timeout for a follower to mark a leader as out-of-reach, default to 15
leader-timeout = 15

# ----

[cluster]

# Zookeeper cluster host, separate by a single blank space
zookeeper-cluster-host = 127.0.0.1:2181 127.0.0.1:2182 127.0.0.1:2183

# Dir for leader in zookeeper, DO NOT contain the last '/' of the leaf dir
zookeeper-leader-dir = /dir0/dir1/dir2/dir3

# Protection period for leader down, used as the time follower must wait to promote,
# the default is 30 seconds
protection-period = 30
```


## 主要逻辑

### 针对 single-point 模式

在该模式下

- elector 总是以 leader 身份启动
- 仅启动 role service 供其他 dms 组件进行 role 查询


### 针对 master-slave 模式

在该模式下

- 启动 local elector ，连接 remote elector
- 启动 role service 供其他 dms 组件进行 role 查询

#### leader 逻辑

1. 每隔 2s ping 一次 remote elector（默认配置为 2s），用于检测 remote 是否仍活着
2. 处理 local elector 退位 abdicate 请求，切换到 follower 逻辑
3. 处理来自 remote elector 的请求
    a. 收到 PING ，意味着出现了“脑裂”，因为只有 remote elector 也成为 leader 才会主动发送 ping ；需要根据 epoch 和 ping counter 来判定如何进行 role 切换
        - 如果 local epoch 更小，则切换为 follower
        - 如果 local epoch 和 remote epoch 相等，但 local ping counter 更小，则切换为 follower
    b. 收到 PONG ，则需要根据收到 pong 消息内容 [role:epoch:count] 判定是否要切换成 follower
    c. 收到 SeekVote 回复否决 reject 票
    d. 收到 Vote 直接忽略
    e. 收到 Abdicate 回复 Promoted
    f. 收到 Promoted 直接忽略


> TODO: 切换时长估算

#### follower 逻辑

1. 处理 local elector 的提升 promote 请求，切换到 leader 逻辑
2. 处理来自 remote elector 的请求
    a. 收到 PING ，则
        - 认为 remote elector 作为 leader 运行良好（重置 leader timeout timer）
        - 按需更新 local epoch
        - 回复 PONG
    b. 收到 PONG 直接忽略（follower 不应该收到 pong）
    c. 收到 SeekVote 回复否决 reject 票（原理上 follower 没有权利投票，实际上 follower 不应该收到该消息）
    d. 收到 Vote 直接忽略（原理上 follower 没有权利被投票，实际上 follower 不应该收到该消息）
    e. 收到 Abdicate ，则表明 remote elector 已经从 leader 上退位了，local elector 回复 Promoted 表明自己将提升为 leader（切换到 leader 逻辑）
    f. 收到 Promoted 啥也不用做

> TODO: 切换时长估算

#### leader --> follower 退位（abdicate）逻辑

- Step 1: 将 local elector 从 leader 切换 follower locally
- Step 2: 发送 RPC 消息给 remote elector 告知自己退位

注意：

- 即使和 remote elector 失联，local elector 依然会完成 abdicate 退位逻辑 

#### follower --> leader 提升（promote）逻辑

注意：

- promote 动作仅针对 local elector ，和 remote elector 无关


### 针对 cluster 模式

略

> NOTE: 暂时不考虑该内容