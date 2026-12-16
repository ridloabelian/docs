---
sidebar_position: 9
---

# Horcrux KMS

Configure a threshold Multi-Party Computation (MPC) remote signer cluster for a
HAQQ validator using [Horcrux](https://github.com/strangelove-ventures/horcrux)
(`v3.x`).

Horcrux splits your validator's Ed25519 consensus key into `(t, n)` threshold
shares across independent signer nodes (cosigners) and uses Raft consensus to
maintain a cluster-wide signing high-water mark. Compared to a single-node
`priv_validator_key.json` or single-host [Tendermint KMS](kms.md), a `2-of-3`
or `3-of-5` Horcrux cluster tolerates signer/sentry node maintenance or
hardware failure without risking double signing.

:::danger Double-signing warning

Never run a `haqqd` node with `priv_validator_key.json` active at the same time
your Horcrux cluster is signing for the same validator key. Always test the full
migration on TestEdge2 (`haqq_54211-3`) before migrating a Mainnet
(`haqq_11235-1`) validator.

:::

## 1. Architecture and Network Ports

A standard production `2-of-3` deployment uses three HAQQ sentry nodes and three
Horcrux signer nodes:

- **3x HAQQ sentry nodes (`haqqd`)**:
  - Expose P2P (`26656`) to the network.
  - Set `priv_validator_laddr` (`1234`) and restrict access via firewall so
    **only** the three Horcrux signer private IPs can reach TCP port `1234`.
- **3x Horcrux signer nodes (`horcrux`)**:
  - Do **not** expose any ports to the public internet.
  - Allow TCP port `2222` (Raft + gRPC MPC communication) **only** between the
    three cosigner private IPs.
  - Connect outbound to each sentry node on TCP port `1234`.

Example private network layout used throughout this guide:

```text
# HAQQ sentry nodes (priv_validator_laddr = tcp://0.0.0.0:1234)
sentry-1: 10.168.0.1
sentry-2: 10.168.0.2
sentry-3: 10.168.0.3

# Horcrux cosigner nodes (p2p port 2222)
signer-1: 10.168.1.1
signer-2: 10.168.1.2
signer-3: 10.168.1.3
```

## 2. Prepare HAQQ Sentry Nodes

Provision and sync your sentry nodes (`haqqd`) first so they are caught up to
the chain tip before cutting over signing:

- Follow [Mainnet from Snapshot](../run-node/mainnet-from-snapshot.md) for
  `haqq_11235-1` (or [Testnet](../run-node/testnet.md) for `haqq_54211-3`).
- Ensure sentries run the recommended `haqqd` release ([Run a Validator](../run-a-validator.md)).
- Leave `priv_validator_laddr = ""` untouched on the sentries until the signer
  cluster is initialized and has imported the validator's last signed state.

## 3. Install Horcrux

Install the same Horcrux `v3.x` binary (for example `v3.3.2`) on a trusted
provisioning machine (used to generate config and shards) and on each of the
three signer VMs:

```sh
TAG="v3.3.2"
wget "https://github.com/strangelove-ventures/horcrux/releases/download/${TAG}/horcrux_${TAG}_linux_amd64.tar.gz"
tar -xzf "horcrux_${TAG}_linux_amd64.tar.gz"
sudo mv horcrux /usr/local/bin/horcrux
rm -f "horcrux_${TAG}_linux_amd64.tar.gz" README.md LICENSE.md
horcrux version
```

On each of the three signer VMs, create a `systemd` service unit at
`/etc/systemd/system/horcrux.service` (adjust `User` and `WorkingDirectory` to
match the dedicated non-root user running Horcrux):

```ini
[Unit]
Description=Horcrux MPC Signer
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=horcrux
WorkingDirectory=/home/horcrux
ExecStart=/usr/local/bin/horcrux start
Restart=on-failure
RestartSec=3
LimitNOFILE=4096

[Install]
WantedBy=multi-user.target
```

Reload `systemd` on each signer VM:

```sh
sudo systemctl daemon-reload
```

## 4. Initialize Cluster Configuration

On your provisioning machine, generate `$HOME/.horcrux/config.yaml` with
`horcrux config init`. Threshold mode (`--sign-mode threshold`) is the default
and requires `threshold > shards / 2` (for example, `--threshold 2` for three
cosigners):

```sh
horcrux config init \
  --node "tcp://10.168.0.1:1234" \
  --node "tcp://10.168.0.2:1234" \
  --node "tcp://10.168.0.3:1234" \
  --cosigner "tcp://10.168.1.1:2222" \
  --cosigner "tcp://10.168.1.2:2222" \
  --cosigner "tcp://10.168.1.3:2222" \
  --threshold 2 \
  --grpc-timeout 1000ms \
  --raft-timeout 1000ms \
  --debug-addr "127.0.0.1:8543"
```

:::note

- Never pass `0.0.0.0` in `--cosigner`; each address must be the private IP or
  hostname reachable by the other cosigners.
- Keep `--debug-addr` bound to `127.0.0.1:8543` (or omit it) so debug/pprof
  and Prometheus endpoints are not exposed on public interfaces.
- Horcrux also offers `--sign-mode single --accept-risk` for non-production
  testing, which does **not** provide MPC fault tolerance or threshold key
  splitting. Do not use single-signer mode on Mainnet.

:::

## 5. Generate ECIES and Ed25519 Key Shards

On the same trusted machine, create a temporary working directory with
restrictive permissions and generate the `secp256k1` ECIES keys used to encrypt
cosigner-to-cosigner communication:

```sh
mkdir -m 700 horcrux-setup && cd horcrux-setup
horcrux create-ecies-shards --shards 3
```

Next, shard your validator's `priv_validator_key.json` into three `2-of-3`
threshold Ed25519 shares. Replace `haqq_11235-1` with `haqq_54211-3` if
migrating a TestEdge2 validator:

```sh
horcrux create-ed25519-shards \
  --chain-id haqq_11235-1 \
  --key-file /path/to/priv_validator_key.json \
  --threshold 2 \
  --shards 3
```

Verify the generated directories:

```text
cosigner_1/
  ecies_keys.json
  haqq_11235-1_shard.json
cosigner_2/
  ecies_keys.json
  haqq_11235-1_shard.json
cosigner_3/
  ecies_keys.json
  haqq_11235-1_shard.json
```

## 6. Distribute Config and Shards to Signers

Copy the shared `config.yaml` and the matching `cosigner_{id}` files into
`$HOME/.horcrux/` on each signer VM:

- On **every** signer (`signer-1`, `signer-2`, `signer-3`):
  - `$HOME/.horcrux/config.yaml`
- On `signer-1`:
  - `$HOME/.horcrux/ecies_keys.json` (from `cosigner_1/`)
  - `$HOME/.horcrux/haqq_11235-1_shard.json` (from `cosigner_1/`)
- On `signer-2` and `signer-3`:
  - Corresponding files from `cosigner_2/` and `cosigner_3/`

Ensure strict permissions on every signer VM:

```sh
chmod 700 "$HOME/.horcrux" "$HOME/.horcrux/state"
chmod 600 "$HOME/.horcrux/config.yaml" \
  "$HOME/.horcrux/ecies_keys.json" \
  "$HOME/.horcrux/haqq_11235-1_shard.json"
```

Verify on a signer that the derived consensus public key (`haqqvalconspub...`)
matches your validator (`haqqd tendermint show-validator`):

```sh
horcrux address haqq_11235-1 haqq
```

## 7. Stop the Validator and Import Signing State

To prevent double signing during migration, halt your existing standalone
validator first and keep it disabled:

```sh
sudo systemctl stop haqqd
sudo systemctl disable haqqd
```

Copy `$HOME/.haqqd/data/priv_validator_state.json` from the stopped validator
to a secure offline backup alongside `priv_validator_key.json`. Then, on
**each** of the three signer VMs, import that state JSON while Horcrux is
stopped:

```sh
horcrux state import haqq_11235-1
```

Paste the contents of `priv_validator_state.json` followed by a blank line when
prompted. `horcrux state import` updates both
`$HOME/.horcrux/state/haqq_11235-1_priv_validator_state.json` and
`$HOME/.horcrux/state/haqq_11235-1_share_sign_state.json`. Confirm the imported
height, round, and step on every signer:

```sh
horcrux state show haqq_11235-1
```

:::warning

Do not proceed until all three cosigners show the exact same `height`, `round`,
and `step` from your stopped validator.

:::

## 8. Start the Horcrux Cluster and Reconfigure Sentries

Start `horcrux` across all three signer VMs at roughly the same time:

```sh
sudo systemctl enable --now horcrux
journalctl -u horcrux -f
```

The cosigners will elect a Raft leader on port `2222` and log connection
retries to `10.168.0.{1,2,3}:1234` until the sentries open their remote signer
listeners.

Now, on **each** HAQQ sentry node:

1. Ensure no local `priv_validator_key.json` remains on the sentry nodes (move
   your original key to offline cold storage).
2. Edit `$HOME/.haqqd/config/config.toml` to enable `priv_validator_laddr` and
   comment out the local key/state paths:

```toml
priv_validator_laddr = "tcp://0.0.0.0:1234"

# priv_validator_key_file = "config/priv_validator_key.json"
# priv_validator_state_file = "data/priv_validator_state.json"
```

3. Verify your firewall allows TCP port `1234` **only** from `10.168.1.1`,
   `10.168.1.2`, and `10.168.1.3`, then restart each sentry:

```sh
sudo systemctl restart haqqd
journalctl -u haqqd -f
```

Confirm in the `horcrux` logs that the cluster connects to the sentries and
begins signing votes/proposals, and check on-chain signing health:

```sh
haqqd status
haqqd query slashing signing-info "$(haqqd tendermint show-validator)" --chain-id haqq_11235-1
```

Once the Horcrux cluster is signing reliably, wipe the temporary
`horcrux-setup/` directory from your provisioning machine.

## Day-2 Operations

- **Check or change the Raft leader:**

  ```sh
  horcrux leader
  horcrux elect 2
  ```

- **Check validator consensus address:**

  ```sh
  horcrux address haqq_11235-1 haqq
  ```

- **Update a cosigner IP or hostname:** Stop `horcrux` on all cosigners, update
  `config.yaml` on all cosigners, remove `$HOME/.horcrux/raft` on every
  cosigner, and start all cosigners together.
