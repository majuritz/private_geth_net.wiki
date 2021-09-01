Mit der Datei [Start Ethereum Network](https://github.com/majuritz/private_geth_net/blob/afd6c9f3a44e372cfa1f231b73e0fbc66fb1efa7/main/Start%20Ethereum%20Network.cmd) kann das Netzwerk gestartet werden.

***

**Chain ID:**

989

***

**Adresse:**

http://localhost:8085

***

**Weitere Befehle für die JS Konsole:**

`geth attach C:/Users/rapado/AppData/Local/Ethereum/PrivateChain/geth.ipc`

`geth attach ipc:\\.\pipe\geth.ipc`

`geth attach http://localhost:<port>`

`personal.newAccount()`

`eth.getBalance("ENTER_ACCOUNT_ADDRESS_HERE")`

`eth.getBalance("0x76b5883615783a317d682ab637a9615ff9db8344")`

`miner.start()`

`miner.stop()`

`admin.nodeInfo.enode`

`admin.addPeer(<enode>)`

`admin.peers`

`debug.setHead(0xC)`

`web3.personal.unlockAccount(web3.personal.listAccounts[0], "rap_acc1", 20000).then(console.log('Account unlocked!'))`

`eth.sendTransaction({from:"0x76b5883615783a317d682ab637a9615ff9db8344", to:"0x2971f9F7c04B05ad434A222e50eC975635ECef16", value: web3.toWei(4, "ether")})`