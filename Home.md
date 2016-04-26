**Warning! MakerOTC is undergoing alpha testing: Proceed at your own risk, and use only small amounts of ETH and MKR.**

The MakerOTC dapp can be accessed via http://makerdao.github.io/maker-otc/

Please report any issues on https://github.com/MakerDAO/maker-otc/issues

# Overview

MakerOTC is a simple on-chain market for all token assets in the Maker registry; MKR, DAI, ETH and more to follow.
It aims to handle the backbone of trade and exchange by focusing on being good for large orders, which needs stuff like custom logic and high security,
but it can also work as a regular exchange if it has a good GUI that handles the order search and does a human-friendly display of the markets.
The "Simple Market" implementation doesn't have a matching engine, but someone could of course write a layer on top of it that provides such an engine.

# Network

The MakerOTC dapp can be accessed via http://makerdao.github.io/maker-otc/

You'll need to run a local Ethereum client, such as `geth`. In the future the dapp can be accessed directly from within Mist, MetaMask and whatever
(light) clients Consensys and EthCore will come up with.

The MakerOTC `SimpleMarket` contract is deployed on both the Ethereum mainnet as well as the "morden" testnet. The Dapp user interface will automatically
detect the network that your client is connected to and access the right contract address accordingly.

You can start the `geth` client as following, to allow MakerOTC to connect to the Ethereum main blockchain:

```
geth --rpc --rpccorsdomain http://makerdao.github.io
```

This will open up the JSONRPC interface (on the default port and interface http://localhost:8545/), and allow Cross-Origin Resource Sharing (CORS) by the
Dapp to connect to your local Ethereum client. If you don't want to allow this, you could [checkout the repository](https://github.com/MakerDAO/maker-otc)
and run the frontend locally instead.

If you want to access the Ethereum "morden" testnet, you should add the `--testnet` argument to the `geth` executable call:

```
geth --rpc --rpccorsdomain http://makerdao.github.io --testnet
```

By default all accounts will be locked, meaning that you can access the MakerOTC orderbook in a read-only fashion. If you want to be able to make a
transaction, then you should ensure that your account(s) is/are unlocked. There are a couple ways to do so; simply from the command line by adding the
`--unlock 0xYourAccountAddress` as commandline argument, obviously replacing `0xYourAccountAddress` with your actual address. This will prompt you for
a password after which this account is locked and transactions from it can be sent. Alternatively you can connect to the `geth` process and [unlock the
account from the Javascript Console](https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console#personalunlockaccount)

Once loaded the MakerOTC dapp will check that your blockchain is fully synchronized and the MakerOTC `SimpleMarket` contract can be found; if not you'll
get a warning or error message.

# Contract

The MakerOTC `SimpleMarket` contract is deployed on both the Ethereum mainnet as well as the "morden" testnet. You can click on the contract address to
inspect the contract on the EtherScan.io blockchain explorer. Note that you shouldn't send any funds to the contract address directly (they will be rejected).
If you want to allow the MakerOTC to access your funds, please read below under [Allowance](#allowance).

# Account
# Balance
# Tokens
# Allowance
# Orderbook
# New order
# My orders
# ETH Wrapper