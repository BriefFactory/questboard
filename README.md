![banner](docs/img/banner.png)

# 🗺️ Questboard

**An escrowed, crowd-fundable bounty board on the gno.land testnet.** Post a job and lock the GNOT reward inside the realm. Anyone can boost the reward. Hunters submit links to their work. The poster awards the whole escrow to one hunter in a single transaction, and if nobody is paid in time, every backer is refunded exactly what they put in.

| | |
|---|---|
| **Live app (gnoweb)** | https://onyx.testnets.gno.land/r/nym-brieffactory001/questboard |
| **Realm path** | `gno.land/r/nym-brieffactory001/questboard` |
| **Chain** | onyx (`onyx-1`), RPC `https://rpc.onyx.testnets.gno.land:443` |
| **On-chain source** | https://onyx.testnets.gno.land/r/nym-brieffactory001/questboard$source |
| **Demo video** | [docs/demo.mp4](docs/demo.mp4) (under 2 minutes, captioned) |

## Why

Bounties fail in two ways: the poster never pays ("great work, budget got cut"), or the money sits with a platform that takes a cut and decides disputes. On gno.land the realm itself can hold the coins and enforce the rules in readable source code.

- **Escrow you can check.** Rewards move into the realm when the quest is posted. Every page shows the realm's real bank balance next to what it owes open quests.
- **Crowd-funded rewards.** Anyone who wants the job done can `Boost` a quest. Contributions are tracked per backer.
- **Guaranteed refunds.** If the poster doesn't award anyone by the end of the review window, *anyone* can call `Expire` and every backer gets their exact share back.
- **Public reputation.** Each address has a record page: wins, GNOT earned, GNOT paid out, and how many quests it let expire after hunters had submitted work.
- **No admin key.** There is no owner and no function that can move escrowed coins except `Award`, `Cancel` and `Expire` under the rules below.

## Screenshots

| The live board: escrow total, active quests by reward |
|---|
| ![The live board: escrow total, active quests by reward](docs/img/board.png) |

| A quest after Award: winner, payout and block on-chain |
|---|
| ![A quest after Award: winner, payout and block on-chain](docs/img/quest-paid.png) |

| Public hunter/poster record |
|---|
| ![Public hunter/poster record](docs/img/record.png) |

## Try it on testnet

Get testnet GNOT from the [faucet](https://faucet.gno.land) (see [docs/gnokey-quickstart.md](docs/gnokey-quickstart.md) if you're new), then:

```bash
R="-gas-fee 100000ugnot -gas-wanted 30000000 -broadcast -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443"
P=gno.land/r/nym-brieffactory001/questboard

# post a quest with a 5 GNOT reward, open for ~1 day (22800 blocks)
gnokey maketx call -pkgpath $P -func Post -args "Title" -args "What you need" -args 22800 -send 5000000ugnot $R mykey
# boost quest #1 by 1 GNOT
gnokey maketx call -pkgpath $P -func Boost -args 1 -send 1000000ugnot $R mykey
# submit work
gnokey maketx call -pkgpath $P -func Submit -args 1 -args "https://github.com/you/work" -args "short note" $R hunterkey
# poster pays the hunter
gnokey maketx call -pkgpath $P -func Award -args 1 -args g1hunter... $R mykey
```

Submitting and awarding also work from the gnoweb page with the Adena wallet (forms and transaction links on each quest page).

## How it works

```mermaid
stateDiagram-v2
    [*] --> Open: Post (+ reward escrowed)
    Open --> Open: Boost / Submit
    Open --> Cancelled: Cancel (poster, no entries) → refund all backers
    Open --> Awarded: Award (poster) → full escrow to hunter
    Open --> Review: deadline passes
    Review --> Awarded: Award (poster, within ReviewBlocks)
    Review --> Expired: Expire (anyone, after review) → refund all backers
```

### Rules

| Rule | Value |
|---|---|
| Minimum reward | 1 GNOT (`1000000ugnot`), ugnot only |
| Minimum boost | 0.1 GNOT |
| Open window | 20 to 700,000 blocks (≈ 1 month) |
| Review window | 22,800 blocks (≈ 1 day) after the deadline |
| Entries | one per hunter (re-submitting updates it), max 50; posters can't enter their own quest |
| Backers | max 50 per quest |
| Award | poster only, to an address that submitted, before deadline + review window |
| Cancel | poster only, only while there are no entries |
| Expire | anyone, after the review window; posters with entries get an `ExpiredUnpaid` mark |

### Security notes

- Payments are read from `unsafe.OriginSend()`, so `Post` and `Boost` require `cur.Previous().IsUserCall()`. A `MsgRun` script or an intermediate realm can't replay an envelope that wasn't meant for this realm.
- Coins leave only through `banker.NewBanker(banker.BankerTypeRealmSend, cur)` inside the three settlement functions, and a quest is marked settled *before* any coins are sent, so a quest can never be paid twice.
- The realm tracks `escrowed` (sum of unsettled rewards) and renders an **Escrow check** against the bank balance on every page.
- All user text (titles, details, notes, links) goes through `gno.land/p/nt/markdown/sanitize/v0`; links must be `http(s)` to become clickable.

### Public API

| Function | Kind |
|---|---|
| `Post(cur, title, details string, openBlocks int64) uint64` | crossing, payable |
| `Boost(cur, id uint64)` | crossing, payable |
| `Submit(cur, id uint64, link, note string)` | crossing |
| `Award(cur, id uint64, hunter address)` | crossing, pays out |
| `Cancel(cur, id uint64)` | crossing, refunds |
| `Expire(cur, id uint64)` | crossing, refunds |
| `Escrowed() int64`, `Balance() int64`, `GetRecord(addr) Record`, `QuestReward(id) (int64, string)` | read |

### gnoweb pages

| Path | Page |
|---|---|
| `:` | the board: escrow totals, active quests sorted by reward, hall of fame, tavern gossip feed, escrow check |
| `:quest/<id>` | one quest: reward, status, the job, entries (with award links), backers, Submit form, boost command |
| `:u/<g1address>` | an address's public record as hunter and poster |
| `:archive` | settled quests |
| `:how` | rules |

## Run and test locally

```bash
for b in gno gnokey gnodev; do
  curl -sSLo $b https://github.com/gnolang/gno/releases/download/v1.8.1-rc.1/${b}_linux_amd64 && chmod +x $b
done
git clone --depth 1 --branch v1.8.1-rc.1 https://github.com/gnolang/gno gno-src
export GNOROOT=$PWD/gno-src

cd realm
gno test -v .     # post/boost/submit/award, expire refunds, cancel, payment validation
gno lint .
gnodev local .    # http://127.0.0.1:8888/r/nym-brieffactory001/questboard
```

The tests check real balances moving: the hunter receives the full escrow on `Award`, each backer gets their exact contribution back on `Expire` and `Cancel`, and invalid payments (too small, wrong denom) are rejected.

## Deploy

```bash
gnokey maketx addpkg -pkgdir realm -pkgpath gno.land/r/<your-namespace>/questboard \
  -gas-fee 100000ugnot -gas-wanted 95000000 -broadcast \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <key>
```

If you deploy under another path, update `realmPath` in `render.gno` and the path in `realmAddr()`.

## Next steps

- Milestone payouts (split a reward across several awards).
- Optional arbiter address chosen at post time for disputes.
- GRC20 rewards alongside GNOT.

## License

MIT © Brief Factory. Built for the Gnome Tavern hackathon with AI-assisted tooling.
