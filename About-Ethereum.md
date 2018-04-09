## Setup Private Chain
Follow the official instruction as [HERE](https://github.com/ethereum/go-ethereum#operating-a-private-network). 
This [VIDEO](https://www.youtube.com/watch?v=1sskorISHic) is also a good reference.
And, 
1. If it complains "_Fatal: Unable to attach to remote geth: dial unix /Users/danielpan/Library/Ethereum/geth.ipc: connect: connection refused_" when attaching, add chain data path as the parameter. `geth attach --datadir {path/to/data}`
2. **Stop geth in terminal**: the best way is to open another terminal, then run `killall -HUP geth`
3. **Create new account**: `geth account new`. More methods see [HERE](https://ethereum.gitbooks.io/frontier-guide/content/creating_accounts.html)