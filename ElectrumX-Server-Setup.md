We have forked [ElectrumX](https://github.com/BTCP-community/electrumx) in order to make changes that specifically support Zclassic and later shielded transactions.

In order to run the server, you need RPC access to a [Zclassic](https://github.com/z-classic/zclassic) full node on the same machine.

# Setup
1) Acquire a linux machine
2) Download a conf file [here](https://github.com/z-classic/zclassic/releases/download/Config/zclassic.conf) and put it here ~/.zclassic/zclassic.conf (create the .zclassic folder if not present)
3) Open the zclassic.conf file and replace rpcuser value with zcl and rpcpassword value with a secure randomly generated value
4) After the rpcport line add 'txindex=1' as a new line
5) Clone Zclassic from [github](https://github.com/z-classic/zclassic)
6) Build Zclassic from instructions
7) Run 'nohup ./src/zcashd -daemon'
8) Download [electrumx-zcl](https://github.com/BTCP-community/electrumx)