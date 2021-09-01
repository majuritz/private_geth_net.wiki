Nach der Installation von Geth, können die Nodes im Netzwerk erstellt werden. Dafür wird die [Genesis Datei](https://github.com/majuritz/private_geth_net/blob/e3dca70b05c15321d89afa307626ce76417f09fa/main/genesis.json) verwendet.

Node 1 läuft auf Port 8085 und wird mit folgendem Befehl erstellt:  
`geth --http --http.port "8085" --datadir C:/Users/rapado/AppData/Local/Ethereum/PrivateChain init C:/Users/rapado/AppData/Local/Ethereum/genesis.json`

Node 2 läuft auf Port 8086 und wird mit folgendem Befehl erstellt:  
`geth --http --http.port "8085" --datadir C:/Users/rapado/AppData/Local/Ethereum/PrivateChain2 init C:/Users/rapado/Desktop/private_geth_net main/genesis.json`

Über die static-nodes.json können die beiden Nodes verknüpft werden. Anschließend können in beiden Nodes (mehrere) Accounts erstellt werden.

Mit der Datei [Start Ethereum Network](https://github.com/majuritz/private_geth_net/blob/afd6c9f3a44e372cfa1f231b73e0fbc66fb1efa7/main/Start%20Ethereum%20Network.cmd) kann das Netzwerk gestartet werden. Daraufhin öffnen sich vier Konsolen. Für die beiden Nodes wird jeweils eine Geth und eine JS Konsole geöffnet.

***
**Accounts Node 1:**

Account 1:  
Adresse: "0x76b5883615783a317d682ab637a9615ff9db8344"  
Passwort: rap_acc1

Account 3:  
Adresse: "0xadEAC10DA700B1A89e03B77dF9E4772511bcC6c0"  
Passwort: rap_acc3

**Accounts Node 2:**

Account 2:  
Adresse: "0x1ba4331869f3e90cb4345c94846f8a6b0cf69516"  
Passwort: rap_acc2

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