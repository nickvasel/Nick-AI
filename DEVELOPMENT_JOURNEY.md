# Nick-AI: From Experiment to Personal AI Infrastructure

## How It All Started

Nick-AI began as a personal experiment between a retired individual with a mechanical background and ChatGPT, working together to build a capable, privately hosted AI assistant.

There was no formal development team, predetermined architecture, or complete roadmap. We started with curiosity, available computer hardware, and a willingness to learn through trial and error.

The original objective was simple: build a local AI assistant that could remember personal information, communicate naturally, access useful tools, and eventually interact with real-world systems.

## Phase One: Open WebUI and Ollama

Our initial platform consisted of Ubuntu, Ollama, Open WebUI, and a relatively small language model.

The original assistant, named Gwen, became our experimental platform. Through Gwen, we explored:

- Persistent memory and personalized conversations.
- Custom tools and functions.
- Local and remote access.
- Hardware and system monitoring.
- Internet search capabilities.
- Physical gate control with authorization safeguards.
- Automated backups and disaster recovery.
- Integration between ChatGPT and a local Codex development environment.

Open WebUI provided a valuable starting point. It allowed us to explore local AI development without having to build an entire application from scratch.

However, as our requirements expanded, so did the complexity of our implementation.

## Learning Through Trial and Error

Not everything worked as expected.

We encountered several challenges during development:

- Inconsistent response times, sometimes resulting in delays of 15–30 seconds.
- Memory retrieval returning unrelated information.
- Memory correction operations that failed or did not persist correctly.
- Increasingly complicated interactions between custom tools, filters, and middleware.
- Backup configurations that initially overlooked important production memory data.
- Dependencies between components that were not immediately apparent.
- Excessive testing and troubleshooting that occasionally consumed more time than the original problem warranted.

These experiences taught us that adding capabilities does not necessarily make an assistant better. Reliability, responsiveness, simplicity, and maintainability are equally important.

We also learned not to accept an AI assistant's claim that an operation succeeded without appropriate verification.

## Phase Two: Expanding the Hardware

As our ambitions grew, we moved beyond the original single-computer configuration.

Our distributed AI infrastructure now includes:

| Component | Configuration |
|---|---|
| Primary computer | Intel Core i7-6700K |
| Primary GPU | NVIDIA RTX 4070 Ti SUPER, 16 GB |
| Secondary computer | Intel Core i7-2600K |
| Secondary GPUs | Two NVIDIA GTX 1070 cards, 8 GB each |
| Combined physical GPU memory | 32 GB |
| Operating system | Ubuntu Linux |
| Inference engine | llama.cpp |
| Language model | Qwen 35B, Q6 quantization |
| Configured context window | 32K tokens |
| Dedicated cluster network | Direct Ethernet connection |

Rather than replacing all our existing hardware, we repurposed an older computer and graphics cards to expand our AI capabilities.

This demonstrated that useful local AI infrastructure can be built incrementally using a combination of older and newer hardware.

## Phase Three: Introducing Cheri

After considerable experimentation with Open WebUI, we began evaluating Cherry Studio as an alternative interface.

Our new assistant was named Cheri.

Cherry Studio offered a different approach to tool integration through the Model Context Protocol (MCP), along with a desktop and mobile experience that better suited our requirements.

Our initial experience with Cheri demonstrated encouraging improvements in everyday usability, responsiveness, and tool integration.

Cheri's existing capabilities include:

- Persistent memory using Mem0 and Qdrant.
- Live system and hardware monitoring.
- GPU temperature and utilization reporting.
- Storage and backup status reporting.
- Internet search through SearXNG.
- Authorized desktop gate opening.
- On-demand vehicle recognition through a security camera.
- Remote mobile access and memory retrieval.

Vehicle recognition runs on the secondary computer's CPU, preserving its GPUs for distributed language-model inference.

Several capabilities remain under development, including secure mobile gate opening, mobile memory management, automatic memory retention, and vehicle-arrival notifications.

## Why We Are Moving Away From Open WebUI

Our decision to transition away from Open WebUI is not a criticism of the project or its developers.

Open WebUI served us well during our initial development and experimentation. Without it, Nick-AI might never have progressed to its current state.

However, our particular requirements evolved beyond the architecture we originally established.

We discovered that some of Cheri's memory, monitoring, and backup operations still depended on the Open WebUI container, even though Cheri's language-model inference was already independent.

Rather than maintaining an application solely to support those dependencies, we decided to pursue a cleaner, more modular architecture.

The transition is being approached carefully. Existing dependencies must be replaced, security safeguards preserved, backups verified, and recovery procedures established before Open WebUI is retired.

## Our Architectural Philosophy

The assistant's interface should not be the foundation of the entire system.

Our intended architecture separates responsibilities:

| Component | Responsibility |
|---|---|
| Cherry Studio | Desktop and mobile interaction |
| llama.cpp | Distributed language-model inference |
| Mem0 and Qdrant | Persistent memory |
| MCP | Tool communication and integration |
| SearXNG | Internet search |
| Kokoro | Local speech infrastructure |
| OpenCV and ONNX | Vehicle recognition |
| Independent backup systems | Data protection and recovery |
| Local Codex Bridge | Separate AI-assisted development workflow |

This approach is intended to allow individual components to be upgraded or replaced without rebuilding the entire infrastructure.

## Security and Reliability

Throughout development, we established several principles:

- Physical operations require trusted authorization.
- Monitoring tools should remain read-only unless modification is explicitly required.
- AI assistants should not receive unrestricted administrative access.
- Credentials and authentication tokens must remain protected.
- Production changes require explicit approval.
- Working configurations must have practical recovery procedures.
- Backups must be verified rather than merely assumed to work.
- Unnecessary complexity should be avoided.
- Completed work and known limitations must be documented.

These principles continue to guide Nick-AI development.

## Human and AI Collaboration

One of the most interesting aspects of Nick-AI is how it has been developed.

The project represents an ongoing collaboration between human practical experience, ChatGPT's technical reasoning, and local Codex-assisted implementation.

The human establishes objectives, evaluates real-world results, makes decisions, and approves consequential changes.

ChatGPT assists with architecture, troubleshooting, planning, and documentation. Local Codex assists with implementation and technical verification.

This collaboration has not been without mistakes. Assumptions have been wrong, implementations have required correction, and some approaches have been abandoned entirely.

That is part of the development process.

The objective is not to demonstrate that AI is infallible, but to demonstrate what humans and AI can accomplish together when they work methodically, question assumptions, and learn from their mistakes.

## Looking Ahead

Nick-AI remains an evolving project.

Our continuing objectives include:

- Complete independence from Open WebUI.
- Secure mobile control of authorized physical systems.
- Reliable automatic memory retention and correction.
- Remote vehicle recognition and arrival notifications.
- Familiar-vehicle recognition.
- Expanded network diagnostics.
- Continued performance improvements.
- Simplified maintenance and recovery.
- Sharing selected, security-reviewed components with the open-source community.

Our goal is not to build the largest or most complicated AI system possible.

Our goal is to build a useful, reliable, responsive, and privately controlled personal AI assistant.

## Final Thoughts

We started without knowing exactly where this project would take us.

We experimented. We made mistakes. We corrected them. We learned when to continue with an approach and when to move on.

Open WebUI was our starting point. Cheri represents the next stage of our development.

The most valuable lesson has been that progress does not require getting everything right the first time. It requires recognizing what is not working, understanding why, and being willing to change direction.

**Keep learning. Keep building. Keep improving.**

— The Nick-AI Project

*Developed through human and AI collaboration.*
