除了通过txn_test_gen_plugin插件方式测试性能，我们还可以直接发送交易给节点。发交易的方法有三种，可以通过cleos、curl、和eosjs三种方式，这里我们简单介绍一下通过js脚本发送交易。

## 环境搭建

### 启动一个节点，可以根据测试需要启动全节点还是BP节点

我们这里目前也根据插件测试方法的部署环境搭建了两个节点

BP节点：
> $ ./nodeos -d ~/eos.data/producer_node --config-dir ~/eos.data/producer_node -l ~/eos.data/logging.json --http-server-address "" -p eosio -e

全节点（不出块）：
> $ ./nodeos -d ~/eos.data/generator_node --config-dir ~/eos.data/generator_node -l ~/eos.data/logging.json  --plugin eosio::wallet_api_plugin --plugin eosio::chain_api_plugin --p2p-peer-address localhost:9876 --p2p-listen-endpoint localhost:5555

### 节点启动之后，需要创建钱包，部署eosio.token合约，给eosio发布代币

> $ ./cleos wallet create
> 
> $ ./cleos set contract eosio ~/eos/build.release/contracts/eosio.bios/ 
> 
> $ ./cleos wallet import 5Kc4kYKiDMHdamai8QHcZ7jTUN5JvbLQJMZTSGtsEPXrZRqypnM
> 
> $ ./cleos create account eosio eosio.token EOS6LuHe5T9GcXP4ZbDND1z1yp6qU3uw84AhU6ohYUWExTmgBZEGW EOS6LuHe5T9GcXP4ZbDND1z1yp6qU3uw84AhU6ohYUWExTmgBZEGW
> 
> $ ./cleos set contract eosio.token ../../contracts/eosio.token/ -p eosio.token@active
> 
> $ ./cleos push action eosio.token create '[ "eosio", "1000000000.0000 EOS", 0, 0, 0]' -p eosio.token

### 创建user1 user2 user3 user4 四个账户

> $ ./cleos wallet import 5KZeRRaMw5QpWvwSpRxCK1ib3UyqZaQ6mDLdmJRZMvuQk72P6KJ
> 
> $ ./cleos wallet import 5JiUe8J3mVxut5djhCFtysVUFhUV1LJcDzPjB16j3D48AXfbz2D
> 
> $ ./cleos wallet import 5JjAmWyrb1TVLkAm8d4h6kqr1BiE1YCHsgDXvLyFQZbyq3i2kd8
> 
> $ ./cleos wallet import 5JQKEf9ZVTAGt29KWqdfww8Mr65NUNQ7Y9S2zaomNa7Q3BtnwB4


> $ ./cleos create account eosio user1 EOS6FhDpkkBmZPBrANjfU7z8rBDgm8xwaYLAg8qBsLYR2AG25APcb EOS6FhDpkkBmZPBrANjfU7z8rBDgm8xwaYLAg8qBsLYR2AG25APcb
> 
> $ ./cleos create account eosio user2 EOS5JaXkrizggfLXoQ5qACvZJVCheJdR3ipKJk6pnF7o5N5uaseMP EOS5JaXkrizggfLXoQ5qACvZJVCheJdR3ipKJk6pnF7o5N5uaseMP
> 
> $ ./cleos create account eosio user3 EOS7waz27CKeMY6KVREJVjn8PY9WP23G6h77hKu4J5ZXSecj5iTAp EOS7waz27CKeMY6KVREJVjn8PY9WP23G6h77hKu4J5ZXSecj5iTAp
> 
> $ ./cleos create account eosio user4 EOS8HyXtXUia42G1bFWxx9ThXx2YzQq5UeeXkYaPkQfMdSUy4aBgq EOS8HyXtXUia42G1bFWxx9ThXx2YzQq5UeeXkYaPkQfMdSUy4aBgq

### 给四个账户中分别存储一些EOS

> $ ./cleos push action eosio.token issue '[ "user1", "1000000.0000 EOS", "memo" ]' -p eosio
> 
> $ ./cleos push action eosio.token issue '[ "user2", "1000000.0000 EOS", "memo" ]' -p eosio
> 
> $ ./cleos push action eosio.token issue '[ "user3", "1000000.0000 EOS", "memo" ]' -p eosio
> 
> $ ./cleos push action eosio.token issue '[ "user4", "1000000.0000 EOS", "memo" ]' -p eosio

查看user1 中的余额是否正确

> $ ./cleos get  currency balance eosio.token user1 EOS

### 启动js脚本

> $ node eostest.js

eostest.js

> Eos = require('eosjs');
> 
> eos = Eos.Localnet({keyProvider: ['5Kc4kYKiDMHdamai8QHcZ7jTUN5JvbLQJMZTSGtsEPXrZRqypnM',
> 
>     '5KZeRRaMw5QpWvwSpRxCK1ib3UyqZaQ6mDLdmJRZMvuQk72P6KJ',
> 
>     '5JiUe8J3mVxut5djhCFtysVUFhUV1LJcDzPjB16j3D48AXfbz2D',
> 
>     '5JjAmWyrb1TVLkAm8d4h6kqr1BiE1YCHsgDXvLyFQZbyq3i2kd8']});
> 
> us=['user1','user2','user3','user4'];
> 
> //us = shuffle(us);
> 
> let c_call = 1;
> 
> let c_ret = 1;
> 
> function transfer(from,to,amount) {
> 
>     console.log(c_call++,'--');
> 
>     eos.transaction('eosio.token', token => {
> 
>         console.log(c_ret++);
> 
>         token.transfer(us[from], us[to], amount+' EOS', '');
> 
>     });
> 
> }
> 
> function loop() {
> 
>         transfer(0, 1, Math.random().toFixed(4));
> 
>         transfer(1, 2, Math.random().toFixed(4));
> 
>         transfer(2, 3, Math.random().toFixed(4));
> 
>         transfer(3, 0, Math.random().toFixed(4));
> 
> }
> 
> let interval_big = 1000;
> 
> let times = 1;
> 
> let interval = interval_big / times;
> 
> function once() {
> 
>     for (let i = 0; i < times; i++)
>     
>         setTimeout(loop, i * interval);
>    
> }
> 
> setInterval(once, interval_big);
> 
> function shuffle(array) {
> 
>     let tmp, current, top =array.length;
> 
>     if(top) while(--top){
> 
>         current =Math.floor(Math.random() * (top + 1));
> 
>         tmp =array[current];
> 
>         array[current] =array[top];
> 
>         array[top] = tmp;
> 
>     }
> 
>     return array;
> 
> }




