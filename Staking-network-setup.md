EXCC Deploy instruction.

1. StakePool
	- Dependecies:
		- AWS: 	Valid keypair or SSH key in authorized_keys on each server,
			Openned SSH port
			Security group with openned RPC ports (default 9666, 9109, 9110, 9111)
			Security group with Nginx port (default 8000) 		
		- EXCC: Cold and Voting wallet (mnemonic, masterpubkey)
			Config files (exccwallet.config, stakepoold.conf, exccstakepool.conf)	

	- MySQL setup (RDS or next to Stakepool WebApp)
		- Setup MySql with `stakepool` user
		- Create database `stakepool`
	- Build `exccd`, `exccwallet`, `stakepoold` and `exccstakepool` binaries
	- StakePool Node setup on AWS EC2 (set up least 2 instances)
		- copy `exccd`, `exccwallet`, `stakepoold` binary to the server
		- generate RPCPASS for rpc connections and choose RPCUSER name
		- run `./exccd -u RPCUSER -P RPCPASS -a EXTERNAL_NODE_IP'
		- run `./exccwallet --create` using Voting wallet mnemonic and provide private WALLETPASS
		- copy `exccwallet.conf` to `~/.exccwallet`
		- edit `~/.exccwallet/exccwallet.conf` according to: Cold wallet masterpubkey, RPCUSER, RPCPASS and WALLETPASS
		- run `./exccwallet'
		- copy `stakepoold.conf` to `~/.stakepoold`
		- edit `~/.stakepoold/stakepoold.conf` according to: Cold wallet masterpubkey, RPCUSER, RPCPASS and Mysql connection
		- run `./stakepoold'
		Note: Use tmux or screen for running binaries
	- StakePool WebApp setup on AWS EC2
		- copy `exccstakepool` binary to the server
		- edit `exccstakepool.conf` according to: Cold and Voting wallets masterpubkeys, Mysql connection,
			RPCUSERs, RPCPASSes, IP addresses of each StakePoll Node, and number of StakePool Nodes
		- copy `exccstakepool.conf` to `~/.exccstakepool`
		- copy `~/.exccwallet/rpc.cert` from each StakePoll Node to StakePool WebApp `~/.exccstakepool` as 
			wallet1.cert, wallet2.cert etc...
		- copy `~/.stakepoold/rpc.cert` from each StakePoll Node to StakePool WebApp `~/.exccstakepool` as 
			stakepoold1.cert, stakepoold2.cert etc...
		- run `./exccstakepool'
		Note: Use tmux or screen for running binaries

2. Mining Node with Staking Wallet
	- Dependecies:
		- AWS: 	Valid keypair or SSH key in authorized_keys on the server,
			Openned SSH port
			Security group with openned RPC port (default 9666)
		- EXCC: New wallet for mining and voting via stakepool
			StakePool Addres and Script Address for voting 
			Config file (staking-exccwallet.config)

	- Build `exccd` and `exccwallet` binaries
	- Mining Node setup on AWS EC2
		- copy `exccd` binary to the server
		- generate RPCPASS for rpc connections and choose RPCUSER name
		- run `./exccd -u RPCUSER -P RPCPASS --generate --miningaddr MININGADDR'
		Note: Use tmux or screen for running binaries
	- Voting Wallet setup on AWS EC2
		- copy `./exccwallet` binary to the server
		- run `./exccwallet --create` using Mining+Staking wallet mnemonic and provide private WALLETPASS
		- copy `staking-exccwallet.conf` to `~/.exccwallet/exccwallet.conf`
		- edit `~/.exccwallet/exccwallet.conf` according to: StakePool Address, Script Address and WALLETPASS
		- run `./exccwallet'
		Note: Use tmux or screen for running binaries
