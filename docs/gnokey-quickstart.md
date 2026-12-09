# gnokey + faucet in 5 minutes (onyx testnet)

A one-page guide to go from nothing to calling a realm on the gno.land testnet.

## 1. Install gnokey

```bash
curl -sSLo gnokey https://github.com/gnolang/gno/releases/download/v1.8.1-rc.1/gnokey_linux_amd64
chmod +x gnokey && sudo mv gnokey /usr/local/bin/
```

(macOS: use `gnokey_darwin_arm64` or `gnokey_darwin_amd64`.)

## 2. Make a key

```bash
gnokey add mykey          # asks for a password, prints your mnemonic: write it down
gnokey list               # shows your g1... address
```

## 3. Get testnet GNOT

Open https://faucet.gno.land, pick **onyx**, paste your `g1...` address. Check it landed:

```bash
gnokey query bank/balances/<g1address> -remote https://rpc.onyx.testnets.gno.land:443
```

## 4. Call a realm

Every write is a `maketx call`. Gas is priced at about 1 ugnot per 1,000 gas, so a `-gas-fee` of 100000ugnot covers up to 100M gas.

```bash
gnokey maketx call \
  -pkgpath gno.land/r/nym-brieffactory001/pixelcommons/v1 -func Paint \
  -args 5 -args 5 -args 8 \
  -gas-fee 100000ugnot -gas-wanted 20000000 -broadcast \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 mykey
```

To send coins with a call (for example to post a bounty), add `-send 1000000ugnot` (1 GNOT = 1,000,000 ugnot).

## 5. Read it in gnoweb

Realms render themselves as Markdown. Open the realm path on the testnet site:

https://onyx.testnets.gno.land/r/nym-brieffactory001/pixelcommons/v1

Or read the raw output from the CLI:

```bash
gnokey query vm/qrender --data "gno.land/r/nym-brieffactory001/pixelcommons/v1:" \
  -remote https://rpc.onyx.testnets.gno.land:443
```

## Common errors

| Error | Fix |
|---|---|
| `out of gas` | raise `-gas-wanted` (the error prints a suggested value) |
| `insufficient fee` | raise `-gas-fee` to at least gas-wanted / 1000 ugnot |
| `account ... does not exist` | the address has never received coins: use the faucet first |
| `package not found` right after a deploy | onyx parks new packages until an approver enables them; wait a few seconds |
