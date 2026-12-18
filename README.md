# Confluxia relayer

A relayer submits users' withdrawals from its own wallet and is paid 0.05% out of the withdrawn amount. Users need no gas. It fetches work from the Confluxia backend, so it needs no public address or open port.

The backend checks each proof before handing it out. A proof names the recipient, the relayer and the fee, so a relayer cannot redirect funds or take more.

## Modes

An admin picks the mode on the web app's Admin page.

- **Private:** every withdrawal goes to one relayer, the address the admin set. It needs only its EVM key and TAO for gas: no hotkey, stake or opt-in. It earns the relay fee, not subnet rewards.
- **Public:** miners relay. The backend picks one at random for each withdrawal, with a chance in proportion to its staked alpha. With the [miner CLI](../miner/README.md): register the hotkey, `confluxia link` the operator address, `confluxia stake` and `confluxia enable-relayer`. Keep TAO on the operator address for gas.

The relayer reads the mode from the backend and follows a change by itself.

## Run

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
confluxia-relayer --wallet miner --evm-key default --hotkey default
```

It asks for the EVM key's password once, then polls every 5 seconds until you stop it. `--hotkey` matters only in public mode. `--max-gas-tao` (default 0.01) is the most gas paid for one withdrawal, and `--once` stops after one. Stop it before `confluxia request-exit`.

The operator key stays on this machine and pays gas, so keep only what gas needs on it.

## Development

`python -m unittest discover -s tests`. The tests are offline.
