# Nick-AI

**Local Intelligence. Personal Assistance. Human Control.**

## About the Project

Nick-AI is an independently developed personal artificial intelligence system designed to operate primarily on locally owned hardware.

The project demonstrates how existing consumer-grade computers, open-source software, and human-AI collaboration can be combined to create a practical, integrated personal AI assistant.

Our assistant, **Cheri**, brings together conversational intelligence, persistent memory, system monitoring, web search, computer vision, mobile accessibility, and secure automation.

## Project Philosophy

- Local processing and data ownership.
- Privacy and security by design.
- Human authorization for consequential operations.
- Practical use of existing hardware.
- Reliable backups and documented recovery procedures.
- Continuous improvement without unnecessary complexity.

## Hardware Architecture

| Component | Main Computer | Secondary Computer |
|---|---|---|
| Processor | Intel Core i7-6700K | Intel Core i7-2600K |
| Graphics | RTX 4070 Ti SUPER | Dual GTX 1070 |
| GPU Memory | 16 GB | 16 GB combined |
| Operating System | Ubuntu Linux | Ubuntu Linux |
| Cluster Connection | Dedicated 2.5Gb Ethernet | Dedicated 2.5Gb Ethernet |

**Total distributed GPU memory: 32 GB**

## AI Inference

- Qwen3.5-35B-A3B
- Q6_K quantization
- 32,768-token context window
- llama.cpp distributed RPC inference
- Three GPUs across two physical computers
- Automated inference services
- Recent observed generation speeds of approximately 32–34 tokens per second

Performance measurements represent observations from the working system rather than standardized benchmarks.

## Accomplishments

### Personal AI Assistant

- Customized Cherry Studio desktop environment.
- Cheri personal AI assistant.
- Secure Android connectivity.
- Open WebUI and Gwen assistant retained as an alternative environment.

### Persistent Memory

- Mem0 and Qdrant integration.
- Cross-conversation memory retrieval.
- Natural-language memory saving.
- Memory correction and targeted forgetting.
- Trusted memory-write verification.

### System Monitoring

- Live monitoring of both computers.
- Monitoring of all three GPUs.
- Temperature, utilization, and memory reporting.
- Storage and backup health monitoring.
- Restricted service diagnostics.
- Read-only operational tools.

### Secure Development Integration

- Custom Local Codex Bridge.
- ChatGPT Work Mode integration.
- Local development and troubleshooting.
- Human authorization safeguards.
- Restricted execution boundaries.
- Documented recovery and rollback procedures.

### Environmental Awareness

- Local image interpretation demonstrated.
- Lightweight CPU-based vehicle detection.
- On-demand front-gate camera analysis.
- Secure desktop gate-opening integration.
- Independent authorization for physical operations.

Native multimodal inference was evaluated but proved too resource-intensive for practical everyday use. Dedicated lightweight vehicle recognition provides a more efficient alternative.

### Search and Voice

- Self-hosted SearXNG web search.
- Kokoro text-to-speech infrastructure.

### Backup and Recovery

- Automated primary backups.
- Encrypted secondary backups.
- Ubuntu system recovery snapshots.
- Backup retention management.
- Archive verification and sample restoration.
- Application-specific recovery procedures.

### Performance Engineering

Targeted application modifications have reduced unnecessary tool discovery and improved operational efficiency.

One observed system-monitoring comparison produced the following results:

| Measurement | Before | After |
|---|---:|---:|
| Response time | 46.3 seconds | 25.8 seconds |
| Input tokens | 50,285 | 15,203 |
| Tool calls | 7 | 1 |

These observations demonstrate the potential benefits of eliminating unnecessary processing. They are not controlled benchmark results.

## Development Roadmap

- Secure mobile gate operation.
- Mobile memory management.
- Remote on-demand vehicle recognition.
- Continued backup and recovery verification.
- Automatic vehicle arrival notifications.
- Familiar-vehicle recognition.
- System organization and housekeeping.

Performance refinement remains an ongoing development objective.

## Human-AI Collaboration

Nick-AI is being developed through collaboration between a retired mechanic, ChatGPT, ChatGPT Work Mode, and Local Codex.

The development approach follows the same principles used in mechanical troubleshooting: understand the system, identify the problem, implement the simplest practical solution, verify the results, and document the work.

The objective is not unrestricted artificial intelligence autonomy. It is a dependable personal assistant that operates within clearly defined human-controlled boundaries.

## Future Open-Source Contributions

Selected components are being considered for public release, including:

- Local Codex Bridge.
- Distributed inference deployment guides.
- Persistent memory integrations.
- System monitoring tools.
- Application performance improvements.
- Lightweight vehicle recognition.
- Architecture and installation documentation.

All components will undergo security, privacy, and licensing reviews before publication.

## Project Status

**Active development**

Nick-AI is an evolving working system. Completed capabilities, experimental features, and future development objectives are documented separately.

Not every capability has undergone exhaustive verification, and no claim of complete disaster-recovery certification is made.

## Acknowledgments

This project builds upon the work of numerous open-source developers and communities, including:

- Qwen
- llama.cpp
- Cherry Studio
- Open WebUI
- Mem0
- Qdrant
- SearXNG
- Kokoro
- OpenCV
- Ubuntu
- Tailscale

Their contributions make projects like Nick-AI possible.

---

**Nick-AI**

*Built through curiosity, determination, practical engineering, and human-AI collaboration.*
