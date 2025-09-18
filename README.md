# Aztec Node Upgrade Guide — Testnet

## 🌐 What is Aztec?

[Aztec](https://aztec.network/) is a **privacy-first Layer 2 blockchain** built on Ethereum.  
It enables developers and users to leverage **zero-knowledge proofs** for private transactions, scaling Ethereum while preserving confidentiality.  

---

## 🚀 Upgrading Your Node to the Testnet

This guide explains how to upgrade an existing Aztec node from **`alpha-testnet`** to the **main `testnet`** with updated configuration.  

### ✅ Prerequisites
- A running Aztec node deployed with Docker Compose.  
- Access to the `docker-compose.yaml` file you originally used.  
- Docker and Docker Compose installed on your machine.  

---

### 🔄 Upgrade Command

Run the following one-liner inside the directory where your `docker-compose.yaml` file is located:

```bash
docker compose down -v && \
rm -rf ~/.aztec/alpha-testnet/data/ && \
sed -i 's|^ *image: aztecprotocol/aztec:.*|    image: aztecprotocol/aztec:2.0.2|' docker-compose.yaml && \
sed -i 's|--network alpha-testnet|--network testnet|g' docker-compose.yaml && \
sed -i 's|./node-data:/data|/root/.aztec/testnet/data/:/data|g' docker-compose.yaml && \
sed -i 's|LOG_LEVEL: debug|LOG_LEVEL: info|g' docker-compose.yaml && \
aztec-up 2.0.2 && \
docker compose up -d
```

---

### 🛠️ What This Command Does

- Stops your running Aztec node.  
- Removes old data
- Updates the Docker image to `aztecprotocol/aztec:2.0.2`.  
- Switches the network from `alpha-testnet` → `testnet`.  
- Updates the volume path to `/root/.aztec/testnet/data/:/data` (for persistent data).  
- Changes the log level from `debug` → `info`.  
- Pulls the new image and restarts the node in detached mode.  

---

### 📂 Updated Volume Path

Your node data will now be stored under:

```
/root/.aztec/testnet/data/
```

This ensures persistence across restarts and future upgrades.  

---

## 🔍 Verification

After upgrade, you can verify the node is running with:

```bash
docker compose ps
```

Check logs with:

```bash
docker compose logs -f
```

### ⚠️ Expected Logs

For now, you may see warnings such as:

```
] WARN: sequencer Cannot propose block 1 at next L2 slot 1350 since the committee does not exist on L1
```

This is expected because the **testnet blocks will only start proposing on Friday**.  
Once the network committee is live, these warnings will disappear as blocks begin to be proposed.  

---

## 📜 Attribution

This upgrade script and documentation were prepared by **[Collins Munene](https://github.com/CollinsMunene/)**.  

---

## 🔗 Useful Links

- 🌐 [Aztec Official Website](https://aztec.network/)  
- 📖 [Aztec Documentation](https://docs.aztec.network/)  
- 🐙 [Aztec GitHub](https://github.com/AztecProtocol)  

