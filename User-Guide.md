# 下载cita-0.8.0的docker镜像

请先确保自己的计算机上已安装好docker，如果没有请参考[官方文档](https://docs.docker.com/engine/installation/)

```bash
docker pull sbwdlihao/cita-0.8.0
```

镜像包含cita 0.8.0运行的所有环境

1. 已经执行了make release，生成了可执行文件
2. 已经执行了cd admintool && ./admintool，生成了4个node的配置文件

镜像文件是黑盒镜像所以比较大（2G），不过可以开箱即用，能帮助你快速进行测试：）

# 运行cita镜像

```bash
docker run -it sbwdlihao/cita-0.8.0 bash
```

成功运行后将会进入交互式bash环境

```bash
root@a8fcb1a7ecca:/# cd /root/cita/
root@a8fcb1a7ecca:~/cita# ls
Cargo.lock  Dockerfile-build  Makefile   admintool  ci.sh      devtools  network     target
Cargo.toml  Dockerfile-run    README.md  chain      consensus  jsonrpc   share_libs  tests
```

cita目录下的admintool含有测试所需要的脚本工具，具体的使用方式参见cita的[README](https://github.com/cryptape/cita/blob/master/README.md)

# 启动cita网络

在启动cita的node前，我们需要先运行rabbitmq-server，启动后直接Ctrl+C中断shell，rabbitmq-server会在后台运行。

```bash
root@a8fcb1a7ecca:~/cita# rabbitmq-server

              RabbitMQ 3.6.6. Copyright (C) 2007-2016 Pivotal Software, Inc.
  ##  ##      Licensed under the MPL.  See http://www.rabbitmq.com/
  ##  ##
  ##########  Logs: /var/log/rabbitmq/rabbit@a8fcb1a7ecca.log
  ######  ##        /var/log/rabbitmq/rabbit@a8fcb1a7ecca-sasl.log
  ##########
              Starting broker...
 completed with 0 plugins.
^C
Session terminated, terminating shell... ...terminated.

root@a8fcb1a7ecca:~/cita#
```

设置节点0

```bash
root@a8fcb1a7ecca:~/cita# ./admintool/release/node0/cita setup 0
setup node0
WARN: This command will clean date of this node!!!
Creating vhost "node0" ...
Setting permissions for user "guest" in vhost "node0" ...
Listing permissions in vhost "node0" ...
guest	.*	.*	.*
```

启动节点0

```bash
root@a8fcb1a7ecca:~/cita# ./admintool/release/node0/cita start 0
starting node0
bin/network -c network.toml                         1487 00:00:00
bin/consensus_tendermint -c consensus.json          1488 00:00:00
bin/jsonrpc --jsonrpc-port 1337                     1489 00:00:00
bin/chain -c genesis.json                           1490 00:00:00
```

节点启动后会打印节点的当前状态，可以看到网络配置文件(network.toml)，共识配置文件(consensus.json)，rpc接口以及链的初始配置(genesis.json)

```bash
root@a8fcb1a7ecca:~/cita# cat ./admintool/release/node0/network.toml
id_card = 0
port = 4000
max_peer = 3
[[peers]]
id_card = 1
ip = "127.0.0.1"
port = 4001
[[peers]]
id_card = 2
ip = "127.0.0.1"
port = 4002
[[peers]]
id_card = 3
ip = "127.0.0.1"
port = 4003
root@a8fcb1a7ecca:~/cita# cat ./admintool/release/node0/genesis.json
{
    "admin": {
        "identifier": "admin",
        "pubkey": "0x22d01d24d184a28fb61e525f6a6a034da653cfa455c7ba2bd55563d68ee9e974b4a05a90ec49f8b6ac1795e0f1ab9171264f0dee97bdd982e6e505b9b846e877",
        "crypto": "SECP"
    },
    "timestamp": 1501061876,
    "prevhash": "0x0000000000000000000000000000000000000000000000000000000000000000"
}root@a8fcb1a7ecca:~/cita#
```

网络配置文件包含本节点id(id_card字段)，网络节点数以及节点的地址。链的初始化文件里面有个admin，应该是区块链的超级管理员。

按照同样的方式启动节点1到3

```bash
root@a8fcb1a7ecca:~/cita# ./admintool/release/node1/cita setup 1
root@a8fcb1a7ecca:~/cita# ./admintool/release/node1/cita start 1
root@a8fcb1a7ecca:~/cita# ./admintool/release/node2/cita setup 2
root@a8fcb1a7ecca:~/cita# ./admintool/release/node2/cita start 2
root@a8fcb1a7ecca:~/cita# ./admintool/release/node3/cita setup 3
root@a8fcb1a7ecca:~/cita# ./admintool/release/node3/cita start 3
```

然后观察区块链状态（随便找一个节点）

```bash
root@a8fcb1a7ecca:~/cita# ./admintool/release/node1/cita chain 1
2017-07-26 12:15:23,315 - INFO - CITA:chain
2017-07-26 12:15:23,369 - INFO - Session initialized
2017-07-26 12:15:23,678 - INFO - Session initialized
2017-07-26 12:15:24,284 - INFO - genesis state 56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421
2017-07-26 12:15:24,284 - INFO - init genesis Genesis { spec: Spec { prevhash: H256(0000000000000000000000000000000000000000000000000000000000000000), timestamp: 1501061876, admin: Admin { pubkey: H512(22d01d24d184a28fb61e525f6a6a034da653cfa455c7ba2bd55563d68ee9e974b4a05a90ec49f8b6ac1795e0f1ab9171264f0dee97bdd982e6e505b9b846e877), crypto: "SECP", identifier: "admin" } }, block: header {prevhash: "\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000" timestamp: 1501061876 commit {state_root: "V\350\037\027\033\314U\246\377\203E\346\222\300\370n[H\340\033\231l\255\300\001b/\265\343c\264!"}}, hash: H256(0d87c3302112e7ffc970683f2db42f9560d3d1d00732125be7cf4720da6a3aee) }
2017-07-26 12:15:24,287 - INFO - init status 0, [13, 135, 195, 48, 33, 18, 231, 255, 201, 112, 104, 63, 45, 180, 47, 149, 96, 211, 209, 208, 7, 50, 18, 91, 231, 207, 71, 32, 218, 106, 58, 238]
2017-07-26 12:15:24,337 - INFO - Session initialized
2017-07-26 12:15:32,339 - INFO - sync_status 0d87c3302112e7ffc970683f2db42f9560d3d1d00732125be7cf4720da6a3aee, 0
2017-07-26 12:15:40,340 - INFO - sync_status 0d87c3302112e7ffc970683f2db42f9560d3d1d00732125be7cf4720da6a3aee, 0
2017-07-26 12:15:48,342 - INFO - sync_status 0d87c3302112e7ffc970683f2db42f9560d3d1d00732125be7cf4720da6a3aee, 0
```

运行一段时间，观察了一下大概是2秒出一个块

```bash
2017-07-26 12:28:37,542 - INFO - current_hash: dd2cbc4895709fa8fab04238fa1d4587cf5548d142f453859042e46c0458c453
2017-07-26 12:28:37,542 - INFO - -------chain update 133-------
2017-07-26 12:28:37,543 - INFO - chain after sync-----133-----133
2017-07-26 12:28:40,526 - INFO - current_hash: 07b617b41b97a8b2c2e5ee82b2c459ecf146b8e86f006fcc73c1d1da7d68c1fd
2017-07-26 12:28:40,528 - INFO - -------chain update 134-------
2017-07-26 12:28:40,528 - INFO - chain after sync-----134-----133
2017-07-26 12:28:43,552 - INFO - current_hash: f6c09a37971953ee29c6a9abd051c8f4225b535aca8041b09e91a09b4c4a49de
2017-07-26 12:28:43,553 - INFO - -------chain update 135-------
2017-07-26 12:28:43,553 - INFO - chain after sync-----135-----135
2017-07-26 12:28:51,553 - INFO - sync_status 637275803895afcc15112c18f1ac6aa025cdbeae9a62ee983e2855e5d99bf2a4, 135
2017-07-26 12:28:55,553 - INFO - current_hash: 637275803895afcc15112c18f1ac6aa025cdbeae9a62ee983e2855e5d99bf2a4
2017-07-26 12:28:55,554 - INFO - -------chain update 136-------
2017-07-26 12:28:55,554 - INFO - chain after sync-----136-----135
2017-07-26 12:28:55,625 - INFO - current_hash: 8db429538430dff00b1557fa900e83af6077fe9325cf7184637776c2c9942fd2
2017-07-26 12:28:55,626 - INFO - -------chain update 137-------
```

# 测试

## 功能测试

我们可以通过jsonrpc访问node提供的rpc服务，具体服务有哪些请参考cita的[jsonrpc文档](https://github.com/cryptape/cita/blob/master/jsonrpc/README.md)

```bash
root@a8fcb1a7ecca:~/cita# curl -X POST --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":74}' 127.0.0.1:1337 && echo
{"jsonrpc":"2.0","id":74,"result":"0x3"}
root@a8fcb1a7ecca:~/cita#
```

命令最后加&& echo是为了回车，对测试输出并无影响。

## 性能测试

> 注意不同测试环境对性能测试会产生较大影响，本次测试环境为：
>
> 宿主机：macOS Sierra 10.12.5，16核 Intel Core i7 2.2GHz， 16GB 1600 MHz DDR3
>
> Docker容器：Linux 4.9.36-moby x86_64，Cpu核数4，内存2GB

可以通过tests目录下的trans_evm进行性能测试，编译好的trans_evm脚本在admintool/release/bin目录下

```bash
root@a8fcb1a7ecca:~/cita/tests/trans_evm# ../../admintool/release/bin/trans_evm -h
trans_evm 0.1
Cryptape
CITA Block Chain Node powered by Rust

USAGE:
    trans_evm [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
        --config <file>    config file for params
```

可以看到只有1个配置文件参数，正好trans_evm目录下有两个配置文件config_create.json和config_call.json

```bash
root@a8fcb1a7ecca:~/cita/tests/trans_evm# cat config_create.json
{
"category": 1,
"ipandport": [
    "127.0.0.1:1340"
],
"txnum": 1,
"threads": 1,
"code":"60606040523415600e57600080fd5b5b5b5b60948061001f6000396000f30060606040526000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff1680635524107714603d575b600080fd5b3415604757600080fd5b605b6004808035906020019091905050605d565b005b806000819055505b505600a165627a7a72305820c471b4376626da2540b2374e8b4110501051c426ff46814a6170ce9e219e49a80029"
}
root@a8fcb1a7ecca:~/cita/tests/trans_evm# cat config_call.json
{
"category": 2,
"ipandport": [
    "127.0.0.1:1340"
],
"txnum": 1,
"threads": 1,
"code":"552410770000000000000000000000000000000000000000000000000000000012345678"
}
```

从ipandport，threads，code这些参数来看应该是交易发送的节点rpc地址，使用多少个线程，交易的code，尝试一下：

```bash
root@a8fcb1a7ecca:~/cita/tests/trans_evm# ../../admintool/release/bin/trans_evm --config config_create.json
================== 53
current tx num: 0, use time:0s
sucess 1, fail 0
 jsonrpc use time:0s
write successfully.[1]
current tx num: 1, use time:0s
send tx num:1, start h:54, end h:55, Total time:0s
```

输出很明显，成功的write了1条交易，write的定义猜测应该是交易写入区块才算write成功，接着把txnum改为1000。

```bash
root@a8fcb1a7ecca:~/cita/tests/trans_evm# ../../admintool/release/bin/trans_evm --config config_create.json
================== 83
current tx num: 0, use time:0s
current tx num: 96, use time:0s
sucess 1000, fail 0
 jsonrpc use time:3s
write successfully.[1000]
current tx num: 396, use time:3s
current tx num: 696, use time:6s
current tx num: 996, use time:9s
current tx num: 1000, use time:12s
send tx num:1000, start h:84, end h:89, Total time:12s
```

所有请求提交成功花费3秒（333TPS），write成功花费12秒（83TPS），更多的测试数据如下表：

| 接收交易节点 | txnum | threads | rpc TPS | write TPS |
| ------ | ----- | ------- | ------- | --------- |
| 1      | 1000  | 1       | 333     | 83        |
| 1      | 10000 | 1       | 303     | 101       |

其它参数接收交易节点数、threads的变更似乎对TPS的影响不大，等后续研究下测试代码是怎么写的。在多线程和多节点均衡交易负载的情况下性能会更高。

## 健壮性测试

主要是测试断开1个节点后重新加入节点能否重新恢复，比如下面是节点3在断开前的最新状态，然后断开节点3

```bash
2017-07-26 17:47:27,868 - INFO - -------chain update 11-------
2017-07-26 17:47:27,868 - INFO - chain after sync-----11-----10
2017-07-26 17:47:30,866 - INFO - current_hash: 8bccf4b480090ba365898357b4008b7a389cc4eda7cb0c75b4d7f2917efe657d
2017-07-26 17:47:30,867 - INFO - -------chain update 12-------
2017-07-26 17:47:30,867 - INFO - chain after sync-----12-----11
^C
root@a8fcb1a7ecca:~/cita# ./admintool/release/node3/cita stop 3
```

查看节点2的chain状态

```bash
root@a8fcb1a7ecca:~/cita# ./admintool/release/node2/cita chain 2
2017-07-26 17:21:42,754 - INFO - current_hash: 2017-07-26 17:31:05,868 - INFO - chain after sync-----14-----13
2017-07-26 17:31:08,882 - INFO - current_hash: 66fb86c8b25fb2cd730ac13f8c95e487724b5c5a5cbc5a3aa5691be72f377215
2017-07-26 17:31:08,882 - INFO - -------chain update 15-------
2017-07-26 17:31:08,882 - INFO - chain after sync-----15-----14
2017-07-26 17:31:11,891 - INFO - current_hash: 374a8c5c3afb5de01ba14d419e9870a621afa8474016d7e7872c0cfa8ebeb987
2017-07-26 17:31:11,891 - INFO - -------chain update 16-------
2017-07-26 17:31:11,891 - INFO - chain after sync-----16-----16
```

节点2能正常共识，good！重启节点3

```bash
root@a8fcb1a7ecca:~/cita# ./admintool/release/node3/cita start 3
starting node3
bin/network -c network.toml                         6575 00:00:00
bin/consensus_tendermint -c consensus.json          6576 00:00:00
bin/jsonrpc --jsonrpc-port 1340                     6577 00:00:00
bin/chain -c genesis.json                           6578 00:00:00
root@a3260c79fd3b:~/cita# ./admintool/release/node3/cita chain 3
2017-07-26 17:48:12,128 - INFO - CITA:chain
2017-07-26 17:48:12,179 - INFO - Session initialized
2017-07-26 17:48:12,229 - INFO - Session initialized
2017-07-26 17:48:12,571 - INFO - init status 12, [96, 2, 88, 80, 222, 94, 119, 187, 171, 83, 12, 5, 176, 220, 93, 78, 41, 83, 191, 157, 248, 222, 186, 119, 233, 79, 124, 28, 61, 207, 179, 231]
2017-07-26 17:48:12,620 - INFO - Session initialized
2017-07-26 17:48:20,625 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:48:28,625 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:48:36,627 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:48:44,628 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:48:52,629 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:49:00,630 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:49:08,631 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:49:16,631 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:49:24,632 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
2017-07-26 17:49:32,634 - INFO - sync_status 60025850de5e77bbab530c05b0dc5d4e2953bf9df8deba77e94f7c1c3dcfb3e7, 12
。。。。。。。
```

节点3不知道是什么情况一直是sync_status状态，可能是遇到bug了。继续关闭节点2，然后观察节点1的chain状态，可以发现节点共识停止，good！

```bash
root@a3260c79fd3b:~/cita# ./admintool/release/node2/cita stop 2
root@a3260c79fd3b:~/cita# ./admintool/release/node1/cita chain 1
2017-07-26 17:54:51,534 - INFO - -------chain update 110-------
2017-07-26 17:54:51,534 - INFO - chain after sync-----110-----110
2017-07-26 17:54:59,535 - INFO - sync_status 60e8da53e1cf594157dddb3fb36b7a627d561a8809513073ed6bdff63cfa35ba, 110
2017-07-26 17:55:07,535 - INFO - sync_status 60e8da53e1cf594157dddb3fb36b7a627d561a8809513073ed6bdff63cfa35ba, 110
2017-07-26 17:55:15,535 - INFO - sync_status 60e8da53e1cf594157dddb3fb36b7a627d561a8809513073ed6bdff63cfa35ba, 110
2017-07-26 17:55:23,535 - INFO - sync_status 60e8da53e1cf594157dddb3fb36b7a627d561a8809513073ed6bdff63cfa35ba, 110
2017-07-26 17:55:31,536 - INFO - sync_status 60e8da53e1cf594157dddb3fb36b7a627d561a8809513073ed6bdff63cfa35ba, 110
```

