- Ref: https://substrate.dev/docs/en/tutorials/start-a-private-network/

# node-01

```
git clone https://github.com/second-state/substrate-ssvm-node.git
cd substrate-ssvm-node

docker run -it --rm \
  --name ssvm \
  -v $(pwd):/root/node \
  -w /root/node \
  secondstate/substrate-ssvm

# in docker
cargo run --release --bin node-template -- purge-chain --base-path ~/node/data --chain local -y
cargo run --release --bin node-template -- \
  --base-path ~/node/data \
  --chain local \
  --alice \
  --port 30333 \
  --ws-port 9944 \
  --rpc-port 9933 \
  --telemetry-url 'ws://telemetry.polkadot.io:1024 0' \
  --validator
```

# node-02

```
git clone https://github.com/second-state/substrate-ssvm-node.git
cd substrate-ssvm-node

docker run -it --rm \
  --name ssvm \
  -v $(pwd):/root/node \
  -w /root/node \
  secondstate/substrate-ssvm

# in docker
cargo run --release --bin node-template -- purge-chain --base-path ~/node/data --chain local -y
cargo run --release --bin node-template -- \
  --base-path ~/node/data \
  --chain local \
  --bob \
  --port 30333 \
  --ws-port 9944 \
  --rpc-port 9933 \
  --telemetry-url 'ws://telemetry.polkadot.io:1024 0' \
  --validator \
  --bootnodes /ip4/<NODE-01-IP>/tcp/30333/p2p/<NODE-01-IDENTITY>
```