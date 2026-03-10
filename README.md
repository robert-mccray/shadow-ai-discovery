# 🕵️ Agentic "Shadow AI" Discovery & Containment

Enterprise developers frequently bypass governed internal AI systems, risking proprietary data exfiltration to public LLMs (Shadow AI). This project acts as a Zero-Trust Egress Monitor that detects and autonomously quarantines these rogue workloads at the network level.

## 🏗️ Architecture
1. **The Sniffer:** A Python engine that parses Kubernetes CoreDNS logs to identify unauthorized outbound requests to public AI endpoints (e.g., Anthropic, OpenAI).
2. **The Autonomous Responder:** Upon detecting an anomaly, the engine dynamically prompts a local, air-gapped LLM (Llama-3).
3. **The Containment:** The AI generates an aggressive, target-specific Kubernetes `NetworkPolicy` to instantly sever all egress traffic (TCP/UDP/ICMP) from the rogue pod, preventing data exfiltration without human intervention.

## 🚀 How to Run Locally
1. Ensure Ollama is running (`ollama run llama3`).
2. Navigate to the `src/` directory.
3. Execute the monitor to scan the mock egress logs: `python monitor.py`
4. Review the auto-generated Kubernetes quarantine YAML in the terminal.