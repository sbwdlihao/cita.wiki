# 下载cita-0.8.1的docker镜像

请先确保自己的计算机上已安装好docker，如果没有请参考[官方文档](https://docs.docker.com/engine/installation/)

```bash
docker pull sbwdlihao/cita-0.8.1
```

镜像包含cita 0.8.1运行的所有环境

1. 已经执行了make release，生成了可执行文件
2. 已经执行了cd admintool && ./admintool，生成了4个node的配置文件

镜像文件是黑盒镜像所以比较大（2G），不过可以开箱即用，能帮助你快速进行测试：）

# 运行cita镜像

```bash
docker run -it sbwdlihao/cita-0.8.1 bash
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
2017-07-31 04:16:56,737 - INFO - current_hash: 0b9cc86a55626dfc3d9c79f5496d7ac2ce3082d3d8a4cf2408eeb491eb6ceabc
2017-07-31 04:16:56,738 - INFO - -------chain update 14-------
2017-07-31 04:16:56,738 - INFO - chain after sync-----14-----13
2017-07-31 04:16:59,762 - INFO - current_hash: 2fae31a3b4c88cc3c09a88c7d0cbca4fbc3197e9b603b3486805e26b55694bcd
2017-07-31 04:16:59,763 - INFO - -------chain update 15-------
2017-07-31 04:16:59,763 - INFO - chain after sync-----15-----15
2017-07-31 04:17:02,765 - INFO - current_hash: 7d9827ab78eb24a31ca5dafcef3f9e28e1b347bdcbf7faf948be1a1731d206a2
2017-07-31 04:17:02,765 - INFO - -------chain update 16-------
2017-07-31 04:17:02,765 - INFO - chain after sync-----16-----16
^C
root@a8fcb1a7ecca:~/cita# ./admintool/release/node3/cita stop 3
```

查看节点2的chain状态

```bash
root@a8fcb1a7ecca:~/cita# ./admintool/release/node2/cita chain 2
2017-07-31 04:17:20,832 - INFO - current_hash: 5971b704f0c2e5caa6809dcfcf6a2190b288c44840d33b8b0aae16fcea60a56d
2017-07-31 04:17:20,832 - INFO - -------chain update 20-------
2017-07-31 04:17:20,832 - INFO - chain after sync-----20-----19
2017-07-31 04:17:23,863 - INFO - current_hash: 45587b9a1b761815be4699d5d405ee577138bfa48a396377fbbab68714462e67
2017-07-31 04:17:23,863 - INFO - -------chain update 21-------
2017-07-31 04:17:23,863 - INFO - chain after sync-----21-----21
2017-07-31 04:17:26,846 - INFO - current_hash: b79ee3dd2ea8fadf36ca720c709f20970834a961314946824f9e5d21706e89d1
2017-07-31 04:17:26,846 - INFO - -------chain update 22-------
2017-07-31 04:17:26,846 - INFO - chain after sync-----22-----21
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
2017-07-31 04:17:56,999 - INFO - chain after sync-----25-----27
2017-07-31 04:17:57,000 - INFO - current_hash: 56f3ded34790781fdab13b10e368f848cfce8b170e59d414fd17818d54337166
2017-07-31 04:17:57,000 - INFO - -------chain update 26-------
2017-07-31 04:17:57,000 - INFO - chain after sync-----26-----27
2017-07-31 04:17:57,000 - INFO - current_hash: 69f4500c332834824ffcf771ffebc81233206ee5aa2e61f491494a904cfca01e
2017-07-31 04:17:57,000 - INFO - -------chain update 27-------
2017-07-31 04:17:57,000 - INFO - chain after sync-----27-----27
2017-07-31 04:17:57,013 - INFO - current_hash: 0ee5bfa33e733489e9ca7240555a7432f4f54139d700c57b2184ac5066c55a5a
2017-07-31 04:17:57,013 - INFO - -------chain update 28-------
2017-07-31 04:17:57,013 - INFO - chain after sync-----28-----28
2017-07-31 04:18:00,011 - INFO - current_hash: 1cc879c384e368fc69fddfa170108827c610e973916cdcc1e08926718ff49f28
2017-07-31 04:18:00,011 - INFO - -------chain update 29-------
2017-07-31 04:18:00,011 - INFO - chain after sync-----29-----29
```

节点3能重新恢复，very good！。同时关闭节点3和节点2，然后观察节点1的chain状态，可以发现节点共识停止，good！

```bash
root@a3260c79fd3b:~/cita# ./admintool/release/node3/cita stop 3
root@a3260c79fd3b:~/cita# ./admintool/release/node2/cita stop 2
root@a3260c79fd3b:~/cita# ./admintool/release/node1/cita chain 1
2017-07-31 04:18:57,119 - INFO - current_hash: 505bb73fc25a1002a7f43f9446fb45ebadd286a7ca8529288f6a57a0f3c30be0
2017-07-31 04:18:57,119 - INFO - -------chain update 46-------
2017-07-31 04:18:57,119 - INFO - chain after sync-----46-----45
2017-07-31 04:19:00,116 - INFO - current_hash: 020b3e5c0e30eda5ed2b5fe22e55a54f2fa7cc499f3ee76c36f3d94cd53e9d97
2017-07-31 04:19:00,117 - INFO - -------chain update 47-------
2017-07-31 04:19:00,117 - INFO - chain after sync-----47-----47
2017-07-31 04:19:03,116 - INFO - current_hash: f257011185fb891384014c402ccd6e3e742d8930888d857448a8ca9f899feaf4
2017-07-31 04:19:03,116 - INFO - -------chain update 48-------
2017-07-31 04:19:03,116 - INFO - chain after sync-----48-----47
2017-07-31 04:19:11,116 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:19:19,117 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:19:27,117 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:19:35,118 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
```

再恢复节点3和节点2，发现都可以恢复，excelent！

```bash
root@a3260c79fd3b:~/cita# ./admintool/release/node3/cita start 3
root@a3260c79fd3b:~/cita# ./admintool/release/node2/cita start 2
root@a3260c79fd3b:~/cita# ./admintool/release/node3/cita chain 3
2017-07-31 04:20:39,150 - INFO - chain after sync-----48-----48
2017-07-31 04:20:47,150 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:20:55,151 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:03,152 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:11,152 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:19,153 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:27,154 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:35,155 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:43,155 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:51,156 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:59,156 - INFO - sync_status 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029, 48
2017-07-31 04:21:59,237 - INFO - current_hash: 63c5c97a86dd0bcb754ce971b3bb3be8da76e7275880418b83c7b4eecdaad029
2017-07-31 04:21:59,237 - INFO - -------chain update 49-------
2017-07-31 04:21:59,238 - INFO - chain after sync-----49-----49
2017-07-31 04:21:59,304 - INFO - current_hash: eae46b9392761df43739459272450cdfa4acde3ee0406788b4f77971cb6187bf
2017-07-31 04:21:59,304 - INFO - -------chain update 50-------
2017-07-31 04:21:59,304 - INFO - chain after sync-----50-----50
2017-07-31 04:22:02,301 - INFO - current_hash: 07c2af5e6601c8f91e0333a97d101be54a29c2a20a8b66fa4888dabae83bae0f
2017-07-31 04:22:02,301 - INFO - -------chain update 51-------
2017-07-31 04:22:02,301 - INFO - chain after sync-----51-----51
2017-07-31 04:22:05,305 - INFO - current_hash: f0129ce4f35b3a958ac9993b33f0a1890df747900c7c19af009491aba353dedc
2017-07-31 04:22:05,305 - INFO - -------chain update 52-------
2017-07-31 04:22:05,305 - INFO - chain after sync-----52-----52
```

