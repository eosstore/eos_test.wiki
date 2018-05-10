在合约eosio.system中主要有transfer、issu、account、currency_stats、delegatebw、undelegatebw、regproducer、unregprod、delegated_bandwidth、total_resources、producer_info、regproxy、unregproxy、voteproducer、voter_info等接口，这里我们主要操作了几个基础接口delegatebw、undelegatebw、regproducer、unregprod、regproxy、unregproxy。

eos/contracts/eosio.system/eosio.system.abi文件中记录了详细的方法和参数，可以自行查看。

**下面是操作的步骤**

**准备工作**

### 1.启动节点，创建钱包

> $./cleos wallet create PW5KcbnXwzw3eAc586UqKJ6Au2vD7GHaWvVab41fz6SsPc2vfzShk

### 2.部署eosio合约

系统部署合约之前都需要部署一个bios合约，这次我们还部署了一个eosio.system合约。

> $./cleos set contract eosio ../../contracts/eosio.bios -p eosio

> $./cleos set contract eosio ../../contracts/eosio.system -p eosio

### 3.导入私钥，创建eosio.token账户,部署合约

> $./cleos wallet import 5JkgLHjSHmT8pWD5vKfH6vjW5jRtekx37rqZpbwF2Au251xqT41

> $./cleos create account eosio eosio.token EOS8cMSi7eiGXC8oWcNfYFf83BRToBoKS4Dp46ERA6Hkb1cCwMn42 EOS8cMSi7eiGXC8oWcNfYFf83BRToBoKS4Dp46ERA6Hkb1cCwMn42

> $./cleos set contract eosio.token ../../contracts/eosio.token/ -p eosio.token

> $./cleos wallet import 5KCMWRwb8GD7L58ok2TgsSn7di21izSEqrgoh5LxxDVaHd8YqF1

> $./cleos create account eosio producer EOS6BQEU1SSJvJJpHi5YoaWdtAJxLbKkD8xSVT7Xyk9jBebnaXQgk EOS6BQEU1SSJvJJpHi5YoaWdtAJxLbKkD8xSVT7Xyk9jBebnaXQgk

### 4.创建基础账户

创建三个账户，voter producer proxy。账户创建可以根据需要，这里我就用到了

> $./cleos wallet import 5KH7WatDfdngs4FuEa4ngAGPsgTsTVHwKUBjaAi1F7MT8FLePYP

> $./cleos create account eosio voter EOS7XJouR3hFbdp9Ym9SqyzEHM4ymhJTFUKLWvnK7DTNJW7BNG9hd EOS7XJouR3hFbdp9Ym9SqyzEHM4ymhJTFUKLWvnK7DTNJW7BNG9hd


> $./cleos wallet import 5KCMWRwb8GD7L58ok2TgsSn7di21izSEqrgoh5LxxDVaHd8YqF1

> $./cleos create account eosio producer EOS6BQEU1SSJvJJpHi5YoaWdtAJxLbKkD8xSVT7Xyk9jBebnaXQgk EOS6BQEU1SSJvJJpHi5YoaWdtAJxLbKkD8xSVT7Xyk9jBebnaXQgk

> $./cleos wallet import 5KM2M8GFtQbCVVK7mAC2fXJFfbo7YdEqBBJcQoki56m3vC7RdyV

> $./cleos create account eosio proxy EOS6w9EzVwc2p59AVhaXqeUtxEXbE2WwyykzjG4kUCqfZebpKcFQh EOS6w9EzVwc2p59AVhaXqeUtxEXbE2WwyykzjG4kUCqfZebpKcFQh

### 5.给voter发布eos币

> $./cleos push action eosio.token create '{"issuer":"eosio", "maximum_supply": "1000000000.0000 EOS", "can_freeze": 0, "can_recall": 0, "can_whitelist": 0}' -p eosio.token

> $./cleos push action eosio.token issue '{"to":"voter","quantity":"100000000.0000 EOS","memo":"issue"}' -p eosio


**准备条件都做好之后，开始正式操作**

### 5. prodcuer账户注册生产者

> $./cleos push action eosio regproducer '{"producer":"producer", "producer_key":"454f53355064556156723438395641384b356a525570736a524d35316847454445584e366a797043424e3535516e4264656f5a4577", "prefs":{"max_storage_size":10485760, "percent_of_max_inflation_rate": 0, "storage_reserve_ratio": 1000, "base_per_transaction_net_usage":0, "base_per_transaction_cpu_usage": 0, "base_per_action_cpu_usage":0, "base_setcode_cpu_usage":0, "per_signature_cpu_usage":0, "per_lock_net_usage":0, "context_free_discount_cpu_usage_num":0, "context_free_discount_cpu_usage_den":0, "max_transaction_cpu_usage":0, "max_transaction_net_usage":0, "max_block_cpu_usage":0, "target_block_cpu_usage_pct":0, "max_block_net_usage":0, "target_block_net_usage_pct":0, "max_transaction_lifetime":0, "max_transaction_exec_time":0, "max_authority_depth":0, "max_inline_depth":0, "max_inline_action_size":0, "max_generated_transaction_count":0, "max_transaction_delay":0 }}' -p producer


### 6.voter委托voter进行投票

> $./cleos push action eosio delegatebw '{"from":"voter","receiver":"voter","stake_net_quantity":"23.0000 EOS","stake_cpu_quantity":"20.0000 EOS","stake_storage_quantity":"10.0000 EOS"}' -p voter

>  executed transaction: 9473af3a6b5fb0de3306a3c14d7cb08a2b18ac82458c88febc8e688a2d9882d0 288 bytes 150528 cycles
>                                                                                                                 
>   eosio <= eosio::delegatebw {"from":"voter","receiver":"voter","stake_net_quantity":"23.0000 EOS","stake_cpu_quantity":"20.0000 ...
>  
>   eosio.token <= eosio.token::transfer {"from":"voter","to":"eosio","quantity":"53.0000 EOS","memo":"stake bandwidth"}
>   transfer
>  
>   voter <= eosio.token::transfer {"from":"voter","to":"eosio","quantity":"53.0000 EOS","memo":"stake bandwidth"}
>  
>   eosio <= eosio.token::transfer {"from":"voter","to":"eosio","quantity":"53.0000 EOS","memo":"stake bandwidth"}

### 7.投票给producer

> $./cleos push action eosio voteproducer '{"voter":"voter","proxy":"","producers":["producer"]}' -p voter

>  eosio <= eosio::voteproducer {"voter":"voter","proxy":"","producers":["producer"]}

如果voter想投票给producer 让 proxy作为代理人的话，可以执行下面的语句

> $./cleos push action eosio voteproducer '{"voter":"voter","proxy":"proxy","producers":["producer"]}' -p voter

### 8.取消委托给voter

> $./cleos push action eosio undelegatebw '{"from":"voter","receiver":"voter","unstake_net_quantity":"23.0000 EOS","unstake_cpu_quantity":"20.0000 EOS","unstake_storage_bytes":"0"}' -p voter

> executed transaction: f96c0ecff055521f3c569737f786e281968dd62c9e7ef2c23b8a38a4bb7cc2d3 280 bytes 129024 cycles
> 
>  eosio <= eosio::undelegatebw {"from":"voter","receiver":"voter","unstake_net_quantity":"23.0000 EOS","unstake_cpu_quantity":"20.0...


### 9.检查balance和票数

> $./cleos get currency balance eosio.token voter

> $./cleos get currency balance eosio.token proudcer

> $./cleos get table eosio eosio producerinfo | jq ".rows[0].owner"

> $./cleos get table eosio eosio producerinfo | jq ".rows[0].total_votes"

### 10.取消注册生产者

> $./cleos push action eosio unregprod '{"producer":"producer"}' -p producer

> executed transaction: 157c818aac0c1797f8492d7688fdff30ce21af100611a754272681cea3690e48 232 bytes 107520 cycles
> 
>  eosio <= eosio::unregprod {"producer":"producer"}


### 11.注册/取消 成为代理人

> $./cleos push action eosio regproxy '{"proxy":"proxy"}' -p proxy

> executed transaction: d337d44c76aedab84ff92852bbee3f053ee763810cd3dce00de796ac86e0178f 232 bytes 104448 cycles
> 
>  eosio <= eosio::regproxy {"proxy":"proxy"}

> $./cleos push action eosio unregproxy '{"proxy":"proxy"}' -p proxy

> executed transaction: cfb43bd43f377f5ed8b46a8bc08478711adfffe0b0e7e90230aeddd60d22f514 232 bytes 105472 cycles
> 
>  eosio <= eosio::unregproxy {"proxy":"proxy"}