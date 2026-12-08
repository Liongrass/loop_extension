# Loop

An [LNbits](https://lnbits.com) extension that lets users move sats from their
LNbits wallet to an on-chain Bitcoin address with a
[Lightning Loop](https://lightning.engineering/loop/) Loop Out swap.

It talks to the Loop daemon running inside
[litd](https://github.com/lightninglabs/lightning-terminal) (Lightning
Terminal), reusing the connection LNbits already has to its funding source.

## Requirements

- LNbits 1.0.0 or later.
- litd as the funding source, with Loop enabled in integrated mode, using
  either the `LndWallet` (gRPC) or `LndRestWallet` (REST) backend. Other
  funding sources are not supported.
- A litd **super macaroon** configured as the funding source macaroon, so
  the same credentials can call both lnd and Loop. One baked with
  `litcli bakesupermacaroon` works, but it grants every permission of every
  daemon in litd. To grant only what LNbits and this extension need, see
  [Restricting the macaroon](#restricting-the-macaroon). Encrypted macaroons
  are not supported.
- For REST: `enablerest=true` in litd. litd doesn't serve REST routes for
  daemons running in remote mode.

The extension adds no settings of its own: it uses the endpoint, TLS cert and
macaroon LNbits loaded from its `.env` or admin UI.

## Installation

Put this repository in your LNbits extensions directory as `loop`, then
enable the extension from the LNbits admin UI and restart LNbits if needed.

## Restricting the macaroon

A macaroon from `litcli bakesupermacaroon` lets LNbits do anything litd can:
spend on-chain funds, open and close channels, create Lightning Node Connect
sessions, use Pool and Taproot Assets. Anyone who compromises LNbits, or any
extension installed in it, gets all of that too.

litd accepts any lnd macaroon whose root key id starts with `0xFFEEDDCC` as a
super macaroon, and checks on every call that it holds the permissions the
call needs. `litcli bakesupermacaroon` can't limit its permissions, but
`lncli bakemacaroon` can:

| Permission | Used for |
| --- | --- |
| `invoices:read` | Watching and looking up invoices |
| `invoices:write` | Creating invoices and hold invoices (`LookupInvoiceV2` needs it too) |
| `offchain:read` | Channel balance, payment status, listing payments, decoding invoices |
| `offchain:write` | Paying invoices |
| `info:read` | `GetInfo`. LNbits' funding source doesn't call it; drop it if nothing else needs it |
| `uri:/looprpc.SwapClient/...` | The six Loop calls this extension makes, and nothing else |

Loop's calls are granted one by one because the entity permissions LoopOut
needs (`loop:out` and `swap:execute`) also allow `SweepHtlc`, which can spend
any swap's HTLC to an address of the caller's choice.

1. Choose a root key id with the super macaroon prefix. Keep it: you need it
   to revoke the macaroon. (Bash's `$(( ))` can't hold this number;
   `printf '%u'` can.)

   ```bash
   ROOT_KEY_ID=$(printf '%u' "0xffeeddcc$(od -An -N4 -tx1 /dev/urandom | tr -d ' \n')")
   echo "$ROOT_KEY_ID"
   ```

2. Bake the macaroon on the node, with `lncli` connected to lnd as usual
   (it needs lnd's admin macaroon). `--allow_external_permissions` lets lnd
   accept Loop's method names, which it doesn't know, so it also won't catch
   a typo in them: check the result in the next step.

   ```bash
   lncli bakemacaroon \
     --root_key_id "$ROOT_KEY_ID" \
     --allow_external_permissions \
     --save_to ~/lnbits.macaroon \
     info:read invoices:read invoices:write offchain:read offchain:write \
     uri:/looprpc.SwapClient/LoopOutTerms \
     uri:/looprpc.SwapClient/LoopOutQuote \
     uri:/looprpc.SwapClient/LoopOut \
     uri:/looprpc.SwapClient/ListSwaps \
     uri:/looprpc.SwapClient/SwapInfo \
     uri:/looprpc.SwapClient/GetInfo
   ```

   Keep the `.macaroon` extension: that's how LNbits tells a file path from
   a hex macaroon.

3. Check it. `lncli printmacaroon --macaroon_file ~/lnbits.macaroon` lists
   its permissions. Then try it through litd (default port and certificate
   shown; adjust them to your setup):

   ```bash
   L="--rpcserver=localhost:8443 --tlscertpath=$HOME/.lit/tls.cert --macaroonpath=$HOME/lnbits.macaroon"
   loop $L getinfo              # works
   loop $L listswaps            # works
   lncli $L walletbalance       # refused: no on-chain access
   loop $L listreservations     # refused: not one of the six Loop calls
   litcli $L sessions list      # refused: no litd sessions
   ```

4. Set the funding source macaroon in LNbits (`LND_GRPC_MACAROON` or
   `LND_REST_MACAROON`, or the admin UI) to the file's path or its hex, and
   restart LNbits. In **Loop**, check that the amount limits show, a quote
   works, and the admin **Get info** card loads.

To revoke the macaroon, run `lncli deletemacaroonid "$ROOT_KEY_ID"`. With its
own root key id, that revokes only this macaroon.

LNbits can still pay invoices from the node's channels and start Loop Outs
with this macaroon, as any funding source must. It can't touch on-chain
funds, manage channels, bake macaroons, create sessions or accounts in litd,
or use Pool, Taproot Assets, Loop In or autoloop settings. LNbits' node
manager, if you use it, needs more permissions and won't work with it.

## Using it

1. Open **Loop** and pick the wallet to pay from.
2. Enter the amount (within Loop's minimum and maximum, shown under the
   field), the destination address and a confirmation target (2 to 100
   blocks, default 9).
3. Tick **Fast** to have the swap published right away. Without it, the
   server may wait up to 30 minutes to batch the swap, which is cheaper.
4. Review the quote and confirm:
   - **You pay over Lightning**: amount plus the swap fee.
   - **Estimated swap fee**: swap fee plus the estimated miner fee.
   - **You receive on-chain**: amount minus the estimated miner fee.

Swaps take a while: the on-chain transaction has to confirm before the swap
completes. **Your swaps** lists each swap's status and refreshes itself while
any swap is still in progress. The ℹ button copies the swap's id (its hash),
which works with `loop swapinfo <id>`.

Admins also get a **Loop daemon** card with Loop's `getinfo` output and a
table of every user's swaps.

## How the money moves

There's no escrow wallet. The swap is paid from the node, and the two
Loop invoices (swap and prepay) are recorded as pending payments in the
user's wallet:

- Before the swap starts, the worst-case cost is reserved in the wallet: the
  swap invoice and prepay, plus LNbits' routing fee reserve and service fee.
  The wallet needs enough balance to cover it, and the usual wallet limits and
  permissions apply.
- If fees have risen since the user saw the quote, the swap isn't started
  (HTTP 409) and the user has to confirm a new quote.
- A background task checks swaps every 30 seconds. It settles each payment
  with its actual routing fee once lnd reports it paid, and fails it only once
  loopd is done with the swap. A temporary failure doesn't count: loopd
  resumes the swap after a restart.
- The swap payment of a swap that succeeded is never failed, because the user
  already has the on-chain funds and loopd pays the swap invoice again if the
  server asks. It stays pending until lnd reports it paid.
- If the prepay couldn't be matched to loopd's payment in lnd, it's charged
  unless lnd has no payment that could be it. Other prepays to the Loop
  server, such as autoloop's, can't be told apart from it, so when a failed
  swap's prepay is charged this way, the log lists the candidates for an
  admin to check.
- On success, the LNbits service fee (if configured) is charged and credited
  to the service fee wallet, as for any other outgoing payment.
- If a swap fails before its swap payment was sent, the reservation is
  released, apart from the prepay if it may have been paid. If a swap
  succeeds but its payments can't be found in lnd, an error is logged for an
  admin to settle.

The miner fee is taken out of the on-chain amount, not the wallet. The
maximum miner fee passed to Loop is 250 times the quoted sweep fee, so a fee
spike doesn't strand the swap.

Swaps carry the label `lnbits-loop:<id>` and the initiator
`LNbits Loop <LNbits version>`, so they can be found in `loop listswaps` and
Loop's logs.

## API

| Method | Path | Key | Description |
| --- | --- | --- | --- |
| GET | `/loop/api/v1/terms` | invoice | Minimum and maximum swap amount |
| GET | `/loop/api/v1/quote?amount=&conf_target=&fast=` | invoice | Quote, including the worst-case total |
| POST | `/loop/api/v1/swaps` | admin | Start a Loop Out |
| GET | `/loop/api/v1/swaps` | invoice | Swaps of the user's wallets |
| GET | `/loop/api/v1/info` | LNbits admin | Loop `getinfo` |
| GET | `/loop/api/v1/swaps/all` | LNbits admin | Swaps of all users |

`POST /loop/api/v1/swaps` takes:

```json
{
  "amount": 250000,
  "address": "bc1q...",
  "max_total": 252000,
  "conf_target": 9,
  "fast": false
}
```

`max_total` is the quote's `max_total`. Starting a swap can take over a
minute, and swaps start one at a time.

## Known limitations

- Swaps from a shared wallet are listed for the wallet's owner, not the user
  it's shared with.
- The confirmation target and fast flag aren't stored with the swap.
- A change to the LNbits service fee setting while a swap is in progress can
  leave the wallet slightly below the reserved amount.

## Development

The extension doesn't use generated gRPC stubs. `loop_grpc_files/loop.proto`
is a trimmed copy of Loop's `client.proto` (with upstream field numbers),
compiled into the descriptor set `loop_grpc_files/loop.desc`, which is loaded
into a private descriptor pool so it can't clash with the lnd protos LNbits
core registers. After changing `loop.proto`, regenerate the descriptor with
`loop_grpc_files/update.sh` (needs `protoc`).

When the extension starts calling another RPC, add its permission to
[Restricting the macaroon](#restricting-the-macaroon): the RPCs are listed in
`helpers.py`.

## License

MIT, see [LICENSE](LICENSE).
