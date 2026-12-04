# Episode-56: Don Wibier's Local LLM Setup

Don Wibier from DevExpress shows off his local LLM setup and what he is able to do with it. 

📺 YouTube video: https://youtu.be/of8fHYZXags

🏠 Code it with AI Home Page: https://codeitwithai.com

## The idea: AnyKey Knowledge

"Total recall" for AI chats. Every conversation with Claude or Copilot, plus pull requests and documents, is stored, indexed and searchable on your own hardware.

- **Never pay twice for the same answer.** Look up what you already asked instead of asking again.
- **Keep private conversations private.** Customer work never leaves the LAN.
- **Keep context between projects.** "What did I do last week?" returns a list of projects and pull requests.

## Hardware

- **Desktop / devbox:** NVIDIA RTX 3060 (12 GB VRAM), 64 GB RAM. It runs all the local models. When it's off, search still works without the local models.
- **Proxmox hosts:** three small second-hand mini PCs (about $50 each on eBay) with no GPU. They run the databases, services and agents.
- **NAS:** holds the storage, including an inbox folder for Word and other documents to index.

## Software

- **Desktop:** Pop!_OS (Linux), with Windows running inside [WinBoat](https://www.winboat.app/) and shared over FreeRDP. There are three llama.cpp server instances, one per model.
- **App:** .NET with a DevExpress Blazor web UI, XPO on PostgreSQL, Qdrant as the vector database, and a background Worker that imports, enriches and indexes.
- **Clients:** the web UI; `akk`, a cross-platform terminal app (Terminal.Gui, Linux and Windows); and an MCP server for Claude Code and other agents.
- **Sources:** Claude exports, Claude Code sessions, Microsoft Copilot (Privacy Dashboard export), GitBucket pull requests and comments, and Office/PDF documents from the NAS.

## Proxmox and containers

Every service runs in its own unprivileged **LXC container** (Debian 12) on Proxmox VE. These are like small VMs: more isolated than Docker, and each one can be backed up whole with Proxmox Backup Server.

| Container                 | Role                                                         |
| ------------------------- | ------------------------------------------------------------ |
| anykey-knowledge          | Web app and API, Worker, Qdrant, CPU embedding fallback      |
| PostgreSQL                | Source of truth for conversations and metadata               |
| Keycloak                  | Single sign-on for the web UI, the CLI (device login) and MCP (OAuth) |
| GitBucket                 | Self-hosted Git, issues and pull requests                    |
| Issue runner *(AnyKeyAI)* | Assign a GitBucket issue to "Claude" and it branches, runs the Claude Code CLI, opens a PR and checks the architecture; Don merges by hand |
| Agent API *(AnyKeyAI)*    | Agents that also use the knowledge base through MCP          |

## Network

- Everything runs on the home LAN. The containers have static IPs on the Proxmox bridge.
- The NAS share is mounted over NFS on the Proxmox host and bind-mounted into the container.
- The devbox serves the models over HTTP to the containers, each with its own API key.
- Nginx Proxy Manager publishes the web app over HTTPS, and Keycloak protects it.

## Which LLM does what

| Model                           | Where                                           | Purpose                                                      |
| ------------------------------- | ----------------------------------------------- | ------------------------------------------------------------ |
| **Qwen3.5-9B** (Q4_K_M)         | devbox GPU, ~5.6 GB                             | Enrichment (summaries, tags, categories) and answering natural-language questions from your own history, all local |
| **Qwen3-Embedding-0.6B** (Q8_0) | devbox GPU, ~2.4 GB, plus a CPU copy in the LXC | Vectors for semantic, multilingual (NL/EN) search; combined with sparse keyword vectors in Qdrant |
| **bge-reranker-v2-m3** (Q8_0)   | devbox GPU, ~0.5 GB                             | Re-orders search results by relevance                        |
| **Claude** (cloud)              | Anthropic                                       | The coding: the original conversations, Claude Code, the issue runner. 12 GB VRAM is too little for local coding models. |

## Links

- Show: [codeitwithai.com](https://codeitwithai.com/) · [GitHub: Code-it-with-AI](https://github.com/Code-it-with-AI/)
- Proxmox: [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment) · [Proxmox Backup Server](https://www.proxmox.com/en/proxmox-backup-server)
- LLM runtime: [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Models: [Qwen3.5-9B GGUF](https://huggingface.co/bartowski/Qwen_Qwen3.5-9B-GGUF) · [Qwen3-Embedding-0.6B GGUF](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF) · [bge-reranker-v2-m3 GGUF](https://huggingface.co/gpustack/bge-reranker-v2-m3-GGUF)
- Data: [PostgreSQL](https://www.postgresql.org/) · [Qdrant](https://qdrant.tech/)
- Auth and proxy: [Keycloak](https://www.keycloak.org/) · [Nginx Proxy Manager](https://nginxproxymanager.com/)
- Code hosting: [GitBucket](https://gitbucket.github.io/)
- App stack: [.NET](https://dotnet.microsoft.com/) · [DevExpress Blazor](https://www.devexpress.com/blazor/) · [DevExpress XPO](https://www.devexpress.com/products/net/orm/) · [DevExpress Office File API](https://www.devexpress.com/products/net/office-file-api/) · [Terminal.Gui](https://github.com/gui-cs/Terminal.Gui)
- Agents: [Claude Code](https://claude.com/claude-code) · [Model Context Protocol](https://modelcontextprotocol.io/) · [mcp-remote](https://www.npmjs.com/package/mcp-remote)
- Desktop: [Pop!_OS](https://pop.system76.com/) · [WinBoat](https://www.winboat.app/) · [FreeRDP](https://www.freerdp.com/)
