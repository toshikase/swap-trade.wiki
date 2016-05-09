### testnet立ち上げ
毎度下記のコマンドを入力するのは手間なので、.shファイルに下記コマンドを記載し、該当ディレクトリで `./geth.sh` する。

```
geth --networkid "id_here" --nodiscover --datadir "path_to_mainnet(testnet)" --genesis "path_to_genesis_json" --port "port_number_here" --mine --unlock "unlock_address_here" --rpc --rpcaddr "localhost" --rpcport "rpc_port_here" --rpccorsdomain "*" console
```

*例*
```
geth --networkid "11" --nodiscover --datadir "~/EthereumProject/test_u/eth_private_net" --genesis "/Users/toshihirokaseda/EthereumProject/test_u/eth_private_net/myGenesis.json" --port "1234" --mine --unlock 0xfffe72483eb0bc804295af2416d2aeb4fa15a8bc --rpc --rpcaddr "localhost" --rpcport "8545" --rpccorsdomain "*" console
```

### 変数型
以下2種類
* uint(整数)　※floatは無い。全て整数で表す。単位はwei
* address(文字列)

### Solファイル書き方

Solファイルは以下のように記述。

```
contract MultiplyContract{
    address public fixed_side;
    address public floated_side;
    uint public price;
    uint public expired_date;
    uint public fixed_rate;
    uint public spread;
    mapping (address => uint) public balanceOfJPY;
    function MultiplyContract(
      address _fixed_side,
      address _floated_side,
      uint _price,
      uint _expired_date,
      uint _fixed_rate,
      uint _spread
      ){
      fixed_side = _fixed_side;
      floated_side = _floated_side;
      price = _price;
      expired_date = _expired_date;
      fixed_rate = _fixed_rate;
      spread = _spread;
    }
    function Execution(uint tibor){
      fixed_side.send(price*fixed_rate);
      floated_side.send(price*(tibor+spread));
    }
    function Edit(uint _fixed_rate, uint _price){
      fixed_rate = _fixed_rate;
      price = _price;
    }
    function () {
      throw;
    }
}```