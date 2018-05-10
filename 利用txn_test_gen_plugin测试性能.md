   eosio自带了一个测试交易的插件**txn_test_gen_plugin**，这个插件提供了一种方法，可以在货币契约上每秒生成给定的事务量。它在内部运行到eosd以减少开销。
   **txn_test_gen_plugin**插件测试eos的性能操作如下：

***

**创建配置和数据目录**

   首先我们先要创建一个空目录来保存config和data数据
   `mkdir ~/eos.data ` ，然后写一个json文件保证交易的调试信息不会打印到console上：
>  cat << EOF > ~/eos.data/logging.json
>  
> {
> 
>    "includes": [],
> 
>    "appenders": [{
> 
>        "name": "consoleout",
> 
>        "type": "console",
>        
>        "args": {
>
>           "stream": "std_out",
> 
>           "level_colors": [{
> 
>              "level": "debug",
> 
>              "color": "green"
> 
>            },{
> 
>              "level": "warn",
> 
>              "color": "brown"
> 
>            },{
> 
>              "level": "error",
> 
>              "color": "red"
> 
>            }]
> 
>        },
> 
>        "enabled": true
> 
>      }],
> 
>    "loggers": [{
> 
>        "name": "default",
> 
>        "level": "info",
> 
>        "enabled": true,
> 
>        "additivity": false,
> 
>        "appenders": [
> 
>          "consoleout"
> 
>        ]}
> 
>    ]}
> 
>  EOF


### 接下来我们开始运行第一个节点（这个节点设置成BP节点）：
> $ ./nodeos -d ~/eos.data/producer_node --config-dir ~/eos.data/producer_node -l ~/eos.data/logging.json --http-server-address "" -p eosio -e

### 运行第二个节点（这个节点设置成全节点）：
> $ ./nodeos -d ~/eos.data/generator_node --config-dir ~/eos.data/generator_node -l ~/eos.data/logging.json --plugin eosio::txn_test_gen_plugin --plugin eosio::wallet_api_plugin --plugin eosio::chain_api_plugin --p2p-peer-address localhost:9876 --p2p-listen-endpoint localhost:5555

### 在全节点（不出块）上创建一个钱包，并且部署好eosio.bios合约
> $ ./cleos wallet create
> $ ./cleos set contract eosio ~/eos/build.release/contracts/eosio.bios/ 

### 用txn_test_gen_plugin 插件初始化eosio账户
> $ curl --data-binary '["eosio", "5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3"]' http://localhost:8888/v1/txn_test_gen/create_test_accounts

注意秘钥的问题，要与config.ini中的eosio私钥配置相同

### 触发插件功能，下面的命令是每秒产生1000个交易的命令，可以根据自己的需要进行修改
> $ curl --data-binary '["", 20, 20]' http://localhost:8888/v1/txn_test_gen/start_generation

### 控制台输出状态

> eosio generated block 9b8b851d... #3219 @ 2018-04-25T16:07:47.000 with 500 trxs, lib: 3218
> 
> eosio generated block e5b3cd5d... #3220 @ 2018-04-25T16:07:47.500 with 500 trxs, lib: 3219
> 
> eosio generated block b243aeaa... #3221 @ 2018-04-25T16:07:48.000 with 500 trxs, lib: 3220


这个测试环境主要在一台主机上运行，可以部署到不同的主机上，并且增加节点数量。

测试时候的数据主要可以测试几组1100TPS、1200TPS、1300TPS、1500TPS、1800TPS、2000TPS
> $ curl --data-binary '["", 20, 22]' http://localhost:8888/v1/txn_test_gen/start_generation  (1100TPS)

> $ curl --data-binary '["", 50, 60]' http://localhost:8888/v1/txn_test_gen/start_generation  (1200TPS)

> $ curl --data-binary '["", 20, 26]' http://localhost:8888/v1/txn_test_gen/start_generation  (1300TPS)

> $ curl --data-binary '["", 20, 30]' http://localhost:8888/v1/txn_test_gen/start_generation  (1500TPS)

> $ curl --data-binary '["", 20, 36]' http://localhost:8888/v1/txn_test_gen/start_generation  (1800TPS)

以此类推....

***

根据EOSIO dawn3.0白皮书上说性能

### 最差情况 - 1000 TPS

### 平均案例 - 3000 TPS

打开JIT编译器后，可以使用运行具有单线程签名验证的解释器的多节点网络来维持3000 TPS。

### 最佳案例-6,000 TPS

一旦实现了并行签名验证，可以假设壁时钟每签名将接近0，因为并行度和签名数量增加。可以通过禁用签名验证来模拟此环境。在这个模型下，可以用JIT编译器在多节点网络上达到6000 TPS。

### 理论案例 - 8000 TPS

如果从等式中删除网络代码，并只关注CPU在关闭签名验证和使用JIT时能够执行的操作，那么可以达到每秒8,000个单线程事务。要在单一链上走得更高，需要实现WebAssembly的并行执行和更高级的调度程序。在这种情况下，使用解释器而不是JIT，我们可以看到2700 TPS。这表明启用JIT的相对简单的改变将使我们的转移性能提高约3倍。这些测量是在MacBook 2.8Ghz i7上进行的。

### 我们可以搭建自己的网络测试环境进行对比分析