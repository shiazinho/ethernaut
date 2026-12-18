# Ethernaut CTF — My Solutions

This repository is **my personal collection of solutions to the [OpenZeppelin Ethernaut](https://ethernaut.openzeppelin.com/) CTF**, crafted by me ([@shiazinho](https://github.com/shiazinho)) while working through the challenges.

It is not a fork of the official Ethernaut repo and it is not a copy of someone else's write-ups: every exploit contract, test and script here was written by me, level by level. The original challenge contracts are vendored inline in the tests only so the exploit can be exercised locally, and the base scaffolding is Foundry's standard template.

The goal is simple — I wanted to keep, for each level, the actual attack code that worked, so the exploit is reproducible and re-runnable instead of sitting in a notes file.

## Solved levels

| Level | Vulnerability | Exploit artifacts |
| --- | --- | --- |
| Alien Codex | Wrapped array index → storage slot collision | `test/Alien.t.sol`, `script/Alien.s.sol`, `prizes/alien.md` |
| Denial | Gas griefing via partner callback / EIP-150 63-64 rule | `test/Denial.t.sol`, `test/Denial2.t.sol`, `test/Denial3.t.sol`, `test/Denial4.t.sol`, `src/Denial.huff`, `src/DenialExploiter.sol`, `src/denial.sh` |
| Gatekeeper One | `tx.origin` check, gas modulo, downcast truncation | `test/GatekeeperOne.t.sol`, `script/GatekeeperOne.s.sol` |
| Gatekeeper Two | `extcodesize == 0` during construction + XOR key | `test/GatekeeperTwo.t.sol`, `script/GatekeeperTwo.s.sol` |
| MagicNumber | Hand-written 10-byte runtime bytecode | `src/MagicNum.huff`, `src/MagicNum.cpp`, `src/MagicNum.sh`, `script/MagicNum.s.sol` |
| NaughtCoin | Timelock applied to `transfer` only | `test/NaughtyCoin.t.sol`, `script/NaughtCoin.s.sol` |
| Preservation | `delegatecall` storage layout collision | `test/Preservation.t.sol`, `script/Preservation.s.sol` |

### The core idea behind each exploit

- **Alien Codex** — `contact` is packed into slot `0` next to `owner`, while `codex`'s length lives in slot `1`. After `makeContact()` and `retract()` the array is empty, but `revise(i)` still writes to `keccak256(1) + i` without checking the index; choosing `i = 2**256 - keccak256(1)` makes that sum wrap to slot `0`, overwriting `owner` with my address. The slot table I used is in `src/alien_storage.md`.
- **Denial** — `withdraw()` forwards *all* remaining gas to `partner.call{value: ...}("")` and requires success. As the partner I burn that gas (or `assert(false)`), so the outer call can never complete and the balance stays locked. Because of the EIP-150 63/64 rule the nested call only receives a shrinking fraction of the available gas, which is exactly why this level took me four attempts: a minimal Huff partner that just executes `invalid`, a fallback that drains gas and then swaps the partner to a plain reverter and re-enters `withdraw()`, and two recursion-based variants from `receive()`.
- **Gatekeeper One** — enter through an attacker contract (`msg.sender != tx.origin`), brute-force the gas offset in a `try/catch` loop for `gasleft() % 8191 == 0`, and build the gate key from the low 16 bits of my address with bit 63 set, so the `uint64` → `uint32` truncation in `gateThree` no longer matches.
- **Gatekeeper Two** — `extcodesize(msg.sender)` is `0` while a constructor is still running, so the attack executes from a constructor; the key is `~uint64(keccak256(abi.encodePacked(this)))`.
- **MagicNumber** — a 10-byte contract returning `42`, written both in Huff and as raw bytecode (`0x60088060093d393df3602a5f5260205ff3`), with the opcode-by-opcode trace in `src/MagicNum.cpp` and a `cast send --create` one-liner.
- **NaughtCoin** — the `lockTokens` modifier only wraps `transfer`. I `approve` a helper contract and let it `transferFrom` the player's balance immediately, skipping the 10-year timelock.
- **Preservation** — `setFirstTime` `delegatecall`s into whatever sits in slot `0`. My exploiter is a storage-layout-compatible stub: the first call points slot `0` at the exploiter itself, the second call runs `setTime` in the proxy's context and writes slot `2`, which is `owner`.

## Work in progress

**Shop** (`test/Shop.t.sol`, `script/Shop.s.sol`) — the approach is the classic gas-dependent `price()` one: the same `view` function, called twice inside `buy()`, must return `0` and then `>= 100`. My current prediction `((gasleft() * 63 / 64) * 63 / 64)` still miscounts the overhead between the two calls, so the exploit does not land reliably yet. It is committed as-is to show the reasoning, not as a finished solution.

## Repository layout

```
.
├── src/          # exploit payloads: Huff sources, bytecode notes, helper contracts
├── script/       # Foundry scripts used to deploy an exploit on-chain
├── test/         # Forge tests: challenge contract + exploit, one file per level
├── prizes/       # saved terminal output proving an exploit ran live
├── lib/          # git submodules: forge-std, openzeppelin-contracts, foundry-huff
└── foundry.toml  # FFI enabled for Huff deployment + remappings
```

Each solved level follows the same pattern: the exploit contract, a `Test` that wires it to the challenge instance, and a `Script` that can broadcast the same deploy and call on a real network.

## Usage

```shell
# clone with the submodules
git clone --recurse-submodules git@github.com:shiazinho/ethernaut.git && cd ethernaut

forge build
forge fmt
```

Tests whose `setUp` constructs the challenge locally run offline — Gatekeeper Two, NaughtyCoin and Preservation, for example:

```shell
forge test --match-path "test/GatekeeperTwo.t.sol"
forge test --match-path "test/NaughtyCoin.t.sol"
forge test --match-path "test/Preservation.t.sol"
```

Tests that target an instance I already deployed on Sepolia need a fork, since the challenge address is hardcoded in them (Alien, Denial 2/3/4, Shop):

```shell
forge test --fork-url $RPC_URL -vvv
```

The Huff-based tests (Denial) additionally require `huffc` on `PATH`, because `foundry-huff` compiles through FFI.

So on a fresh checkout a plain `forge test` reports failures for exactly those two reasons — missing `huffc`, and no fork for the suites pointed at my live Sepolia instances. The offline suites listed above are the ones that pass with no extra setup.

Running an exploit against a live instance:

```shell
forge script --rpc-url $RPC_URL --account <keystore> script/Alien.s.sol --tc Deployer --broadcast
cast send --account <keystore> --rpc-url $RPC_URL <deployed-exploiter> "exploit()"
```

`prizes/alien.md` is a saved terminal log of exactly that flow for the Alien Codex level, as proof the exploit worked on-chain and not only in a local EVM.

## CI

`.github/workflows/test.yml` runs `forge fmt --check`, `forge build --sizes` and `forge test -vvv` on every push and pull request.

## Credits and disclaimer

- The challenges belong to [OpenZeppelin Ethernaut](https://github.com/OpenZeppelin/ethernaut); all rights to the challenge contracts remain theirs.
- Everything under `src/`, `test/` and `script/` is my own exploit code, published for educational purposes only.
- These techniques are for authorised CTF environments and your own contracts. Do not run them against systems you do not own or have permission to test.
