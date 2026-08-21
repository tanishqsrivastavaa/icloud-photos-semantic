<div align="center">

# 🖼️ iCloud Photos Semantic Search

**Search your local iCloud Photos library by *meaning*, not filenames.**

*"sunset at the beach"* → the photos. Just like on-device iPhone search — for your synced library on your own machine.

![Status](https://img.shields.io/badge/status-WIP-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Infra-Docker%20Compose-2496ED?logo=docker&logoColor=white)

</div>

---

## 📖 About

If you sync iCloud Photos to your Mac, you have thousands of photos sitting in a folder structure only macOS understands. This project brings **semantic search** to that local library: photos are embedded by content, queries are embedded too, and matches happen in vector space — so *"dog running in snow"* finds the right picture even though no filename or album says so.

> ⚠️ **Work in progress** — the repository currently contains project scaffolding (`uv` package + Docker Compose) while the indexing pipeline is built out.

## 🎯 Goal

1. Index the local iCloud Photos library (embeddings per photo)
2. Store vectors in a vector-capable store (Postgres + pgvector via Docker Compose)
3. Accept natural-language queries and return ranked photo results

## 🚀 Setup

Requires [`uv`](https://docs.astral.sh/uv/) and Docker.

```sh
git clone https://github.com/tanishqsrivastavaa/icloud-photos-semantic.git
cd icloud-photos-semantic
uv sync
docker compose up -d      # start the backing services
uv run main.py            # entrypoint (WIP)
```

## 📁 Project Structure

```
icloud-photos-semantic/
├── main.py              # Entrypoint (WIP)
├── docker-compose.yml   # Backing services
└── pyproject.toml       # Package config (uv-managed)
```
