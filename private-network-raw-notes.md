**** 25-Apr-2017 ****

Userful Information
Shared Google Doc: https://docs.google.com/document/d/1zkgxMXGIJZYr8ltISHn3fwsSZKU8Bv4p5NtwG39kJr0/edit
Downloaded Geth&Tools to get bootnode: https://gethstore.blob.core.windows.net/builds/geth-alltools-linux-amd64-1.6.0-facc47cb.tar.gz

https://github.com/ethereum/go-ethereum#operating-a-private-network (out of date genisus configuration)
https://github.com/ethereum/go-ethereum/wiki/Private-network (we used this documentation)

I removed the alloc statement from the genisus configuration

Running the bootnode:
bootnode -genkey boot.key -verbosity 9
bootnode -nodekey boot.key -verbosity 9

geth --datadir ./data --networkid 15 --bootnodes enode://265b7fdbf11fa922fa19adf8b1f5bd0f275b39ff2fb839a2e718058739fc7077547a94e297062934b52689a58b8e8449a87374040d80bfe055b4ef1a20c92d2f@192.168.43.58:30301

*** 11-May-17 ****
> personal.newAccount()
Passphrase: BlueGreen
Repeat passphrase: BlueGreen
INFO [05-11|17:44:00] New wallet appeared                      url=keystore:///home/mark/dev/apps/… status=Locked
"0x56370fee22cf189e9b0a1f677d30132df4299668"


command line for connecting to bootnode and mining once I had created an account:
geth --datadir ./data --networkid 15 --bootnodes enode://2a31a70ddf4d52cf52dc2d0eb29555617be700f4a3ec366fb22876a8a9de0c07f84aa32c7721143ec8bb5f7041032735c59882f45b969392595d7f4bddbab3ce@192.168.43.80:30301 -mine\
  --etherbase 0x56370fee22cf189e9b0a1f677d30132df4299668 --minerthreads=1

!!! ARGH the difficulty was set too high !!!
