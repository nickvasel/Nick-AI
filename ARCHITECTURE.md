# Nick-AI — System Architecture

## 1. Overview

Nick-AI is a distributed, locally hosted personal artificial intelligence system designed around modularity, data ownership, security, reliability, and efficient use of existing hardware.

The architecture separates AI inference, conversational interfaces, persistent memory, external integrations, system monitoring, and development operations.

This allows individual components to be maintained or improved without unnecessarily disrupting the entire system.

## 2. Architecture Diagram

```mermaid
flowchart TD
    User[Human Operator]
    CG[ChatGPT Work Mode]
    Codex[Local Codex Bridge]
    Desktop[Cherry Studio - Cheri]
    Mobile[Android Client]
    Gwen[Open WebUI - Gwen]
    LLM[llama.cpp Inference Server]
    GPU1[Main PC - RTX 4070 Ti SUPER]
    RPC[Dedicated 2.5Gb Ethernet - RPC]
    GPU2[Second PC - Dual GTX 1070]
    MCP[MCP Integration Layer]
    Memory[Mem0 and Qdrant]
    Search[SearXNG Search]
    Monitor[System Monitoring]
    Vision[CPU Vehicle Recognition]
    Approval[Human Authorization]
    Automation[Physical Automation]
    Backup[Backup and Recovery]

    User --> Desktop
    User --> Mobile
    User --> Gwen
    User --> CG
    CG --> Codex
    Desktop --> LLM
    Mobile --> LLM
    Gwen --> LLM
    LLM --> GPU1
    LLM --> RPC
    RPC --> GPU2
    Desktop --> MCP
    Mobile -->|Restricted access| MCP
    MCP --> Memory
    MCP --> Search
    MCP --> Monitor
    MCP --> Vision
    MCP --> Approval
    User --> Approval
    Approval --> Automation
    Memory --> Backup
    Desktop --> Backup
    Codex --> Backup
```

This diagram represents the logical architecture rather than exact network routes, authentication mechanisms, or implementation details.

## 3. Physical Infrastructure

### Main Computer

| Component | Specification |
|---|---|
| Processor | Intel Core i7-6700K |
| GPU | NVIDIA RTX 4070 Ti SUPER |
| VRAM | 16 GB |
| Operating System | Ubuntu Linux |
| Network | Dual-port 2.5Gb Ethernet |

Primary responsibilities:

- AI inference coordination.
- Desktop conversational interfaces.
- Persistent memory services.
- MCP integrations.
- System monitoring.
- Secure development integration.
- Backup coordination.

### Secondary Computer

| Component | Specification |
|---|---|
| Processor | Intel Core i7-2600K |
| GPUs | Two NVIDIA GTX 1070 |
| VRAM | 16 GB combined |
| Operating System | Ubuntu Linux |
| Network | Dedicated 2.5Gb Ethernet connection |

Primary responsibilities:

- Distributed GPU inference.
- CPU-based vehicle recognition.
- Remote system monitoring.
- Secure remote administration.

### Combined Computing Resources

The system provides 32 GB of nominal distributed GPU memory across three graphics cards.

Distributed VRAM is not equivalent to a single GPU with 32 GB of memory. Model placement, network bandwidth, context allocation, and RPC overhead influence achievable performance.

## 4. Network Architecture

The main computer uses separate Ethernet interfaces for general network connectivity and dedicated communication with the secondary computer.

The dedicated connection operates at a negotiated speed of 2.5Gb per second, full duplex.

Distributed inference communication uses a restricted SSH tunnel.

Remote mobile access uses Tailscale with authenticated, restricted service endpoints.

Private addresses, credentials, and detailed security configurations are intentionally excluded from this public-facing architecture document.

## 5. AI Inference Layer

| Component | Configuration |
|---|---|
| Language model | Qwen3.5-35B-A3B |
| Quantization | Q6_K |
| Context window | 32,768 tokens |
| Inference engine | llama.cpp |
| Distributed processing | llama.cpp RPC |
| GPU configuration | One Ada Lovelace GPU and two Pascal GPUs |

The model is distributed across all three GPUs using explicit device placement.

Persistent inference services reduce the need to reload the model for ordinary conversations.

Recent observed generation speeds are approximately 32–34 tokens per second.

These results are workload-dependent and are not standardized benchmarks.

## 6. Conversational Interfaces

### Cheri — Primary Assistant

Cherry Studio provides the primary desktop conversational environment.

Cheri integrates:

- Local language-model inference.
- Persistent memory.
- System monitoring.
- Web search.
- Secure automation.
- Vehicle recognition.
- Restricted mobile accessibility.

### Gwen — Alternative Assistant

Open WebUI provides an established alternative conversational environment.

Gwen retains existing local inference and memory integrations, providing an alternative interface when needed.

### Android Access

The Android interface communicates with selected local services through authenticated remote connections.

Current mobile capabilities are restricted to approved read-only tools.

Memory modification, physical automation, and additional remote integrations require separate implementation and verification.

## 7. Persistent Memory Architecture

The memory subsystem combines Mem0 and Qdrant with custom integration components.

Its purpose is to retain useful information across independent conversations without indiscriminately storing every interaction.

Verified desktop capabilities include:

- Memory retrieval.
- Natural-language memory saving.
- Correction of existing information.
- Targeted forgetting.
- Verification of memory-write results.

Selective automatic retention is an ongoing verification area.

The desktop conversational interfaces reuse the existing memory infrastructure rather than maintaining unnecessary duplicate databases.

## 8. Model Context Protocol Integration

MCP provides a modular interface between the assistant and specialized local services.

| Integration | Function |
|---|---|
| Memory Manager | Persistent memory operations |
| System Monitor | Hardware and resource reporting |
| Backup Diagnostics | Backup health and verification reporting |
| Service Diagnostics | Restricted operational troubleshooting |
| SearXNG | Self-hosted web search |
| Vehicle Recognition | On-demand CPU-based image analysis |
| Secure Automation | Independently authorized physical operations |

Read-only tools and consequential operations are treated differently.

The language model's ability to request an operation does not constitute authorization to execute it.

## 9. Development Architecture

Nick-AI uses a collaborative development workflow involving:

- ChatGPT.
- ChatGPT Work Mode.
- Local Codex.
- A custom Local Codex Bridge.
- Human review and authorization.

The bridge connects the development environment to authorized local resources.

The development philosophy emphasizes read-only investigation before modification, narrowly scoped changes, verified recovery copies, and explicit approval for consequential operations.

Intermittent tool availability across new development sessions remains a documented limitation.

Direct Cheri-to-Codex approval-controlled execution is deferred.

## 10. Computer Vision

Native multimodal inference was evaluated using the local language-model infrastructure.

Although functional image interpretation was demonstrated, its resource requirements and processing time made it unsuitable for routine use.

A lightweight CPU-based recognition subsystem was developed as an alternative.

Its design emphasizes:

- On-demand image acquisition.
- Restricted camera access.
- CPU-based processing on the secondary computer.
- Preservation of GPU resources for language-model inference.
- Temporary image cleanup.
- Separation of recognition and physical automation.

Vehicle recognition does not independently authorize physical operations.

## 11. Performance Optimization

Performance engineering is a continuous development objective.

One targeted optimization reduced unnecessary tool-discovery operations within Cherry Studio.

| Measurement | Before | After | Approximate Reduction |
|---|---:|---:|---:|
| Response time | 46.3 seconds | 25.8 seconds | 44% |
| Input tokens | 50,285 | 15,203 | 70% |
| Tool calls | 7 | 1 | 86% |

These measurements represent observed system behavior rather than controlled benchmark testing.

The optimization preserves existing authorization requirements and other tool-discovery behavior.

## 12. Storage and Recovery

The system separates operating-system storage from persistent project data.

Recovery infrastructure includes:

- Dedicated persistent-data storage.
- Automated primary backups.
- Encrypted secondary backups.
- Ubuntu recovery snapshots.
- Application-specific backups.
- Backup retention policies.
- Verification and sample restoration.
- Documented rollback procedures.

Successful archive verification and sample restoration do not constitute complete disaster-recovery certification.

## 13. Security Principles

Nick-AI is designed around the following principles:

1. Human control over consequential decisions.
2. Least-privilege service access.
3. Restricted and authenticated network communication.
4. Independent authorization for physical operations.
5. Protection of credentials and private information.
6. Separation of read-only and write-capable tools.
7. Verified recovery copies before consequential changes.
8. Preservation of working infrastructure.
9. Documented configuration and recovery procedures.
10. No unrestricted autonomous execution.

## 14. Project Documentation

The project maintains an authoritative private master record containing implementation history, configuration details, verification results, dependencies, and recovery procedures.

Public-facing documentation is maintained separately to prevent accidental disclosure of sensitive operational information.

Selected components may eventually be released under appropriate open-source licenses following security, privacy, and licensing reviews.

## 15. Architectural Objectives

The long-term objective is to create a dependable personal AI assistant that combines local intelligence with practical everyday capabilities.

The system should remain understandable, maintainable, recoverable, and under human control.

Future improvements will prioritize functionality, responsiveness, security, and efficient resource utilization rather than unnecessary complexity.

---

**Nick-AI**

*Local Intelligence. Personal Assistance. Human Control.*
