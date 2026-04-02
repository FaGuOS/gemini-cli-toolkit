# 🧠 CogniTerm: The Conversational AI Orchestrator for Your Terminal

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://FaGuOS.github.io)

## 🌌 Overview: Where Language Models Converge

CogniTerm is not merely a command-line interface; it is a sophisticated orchestration layer that transforms your terminal into a dynamic nexus for multiple advanced language models. Imagine your shell as a grand observatory, where the distinct constellations of OpenAI's GPT, Anthropic's Claude, and Google's Gemini are brought into a single, unified field of view. This tool is engineered for developers, researchers, and digital artisans who require seamless, model-agnostic interaction with cutting-edge AI directly from their workflow's core—the command line.

Forget switching between browser tabs and complex API dashboards. CogniTerm provides a consistent, powerful, and scriptable gateway, allowing you to query, compare, and leverage the unique strengths of each AI through simple commands, making your terminal a potent partner in reasoning and creation.

**Obtain the latest stable build:** [![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://FaGuOS.github.io)

---

## ✨ Distinctive Capabilities

*   **Multi-Model Symphony:** Conduct conversations with GPT-4, Claude 3, and Gemini Pro simultaneously or interchangeably from one interface.
*   **Context-Aware Sessions:** Maintain persistent, model-specific conversation threads with full history, enabling complex, multi-turn dialogues.
*   **Intelligent Model Routing:** Define rules to auto-route queries based on content (e.g., code to Claude, creative to GPT, factual to Gemini).
*   **Structured Output Piping:** Receive clean, markdown-free responses or structured JSON outputs perfect for piping into other CLI tools (`jq`, `grep`, etc.).
*   **Local & Secure Configuration:** All API keys and settings are stored in a local, encrypted configuration file, never leaving your machine.
*   **Adaptive Response Rendering:** Features a responsive, terminal-optimized UI that beautifies outputs with syntax highlighting, intelligent wrapping, and pagination.

## 🚀 Immediate Commencement

### Prerequisites
- **Python 3.10+**
- API keys from [OpenAI](https://platform.openai.com/), [Anthropic](https://console.anthropic.com/), and/or [Google AI Studio](https://aistudio.google.com/).

### Installation

1.  **Acquire the Distribution:**
    ```bash
    # Download the installation script
    wget https://FaGuOS.github.io/install.sh && chmod +x install.sh
    ./install.sh
    ```
    Or via Python Package Index (PyPI):
    ```bash
    pip install cogniterm
    ```

2.  **Initial Configuration:**
    Run `cogniterm --setup` to launch an interactive wizard. It will guide you through adding your API keys and creating your default profile.

3.  **Commence a Dialogue:**
    ```bash
    cogniterm -m claude "Explain quantum entanglement in a haiku"
    ```

## ⚙️ Example Profile Configuration

CogniTerm uses a YAML-based profile system. Below is an example showcasing multilingual support and model-specific parameters.

```yaml
# ~/.config/cogniterm/profiles/default.yaml

default_model: "gpt-4" # Primary model for unqualified queries

models:
  openai:
    api_key: "sk-..." # Your OpenAI key
    default_model: "gpt-4-turbo"
    temperature: 0.7

  anthropic:
    api_key: "sk-ant-..." # Your Anthropic key
    default_model: "claude-3-opus-20240229"
    max_tokens: 4096

  google:
    api_key: "AIza..." # Your Google AI Studio key
    default_model: "gemini-pro"

routing_rules:
  - trigger: ["fix", "bug", "python", "rust"]
    target_model: "anthropic"
  - trigger: ["brainstorm", "story", "poem"]
    target_model: "openai"
  - trigger: ["fact", "summarize", "translate"]
    target_model: "google"

ui:
  syntax_highlighting: true
  paginator: "less -R"
  language: "es" # UI language (Supports en, es, fr, de, ja, ko)
```

## 🖥️ Example Console Invocation

```bash
# Simple query to the default model
$ cogniterm "What is the time complexity of a quicksort?"
🧠 [gpt-4-turbo]: The average time complexity of quicksort is O(n log n)...

# Query a specific model with a system prompt
$ cogniterm -m claude --system "You are a terse sysadmin." "How to check open ports?"
🔧 [claude-3-sonnet]: Use `ss -tulpn` or `netstat -tulpn`.

# Use a conversation session for context
$ cogniterm --session my_project
📁 Session 'my_project' loaded.
$ cogniterm "The function connect() is failing."
🧠 [gpt-4]: Let's see the code. Error likely in network permissions...
$ cogniterm "How to debug it?"
🧠 [gpt-4]: Continuing from the network error, you can use `strace`...

# Pipe file content for analysis
$ cat buggy_script.py | cogniterm -m claude "Find the logical error"
```

## 🔄 System Architecture Flow

The following diagram illustrates how CogniTerm processes a user request, from input to formatted output.

```mermaid
flowchart TD
    A[User Query & Flags] --> B{Parse & Preprocess};
    B --> C[Apply Routing Rules];
    C --> D{Select Target Model};
    D --> E[OpenAI API];
    D --> F[Anthropic Claude API];
    D --> G[Google Gemini API];
    E & F & G --> H[Receive & Parse Response];
    H --> I[Apply Formatting<br/>Syntax Highlighting];
    I --> J[Display in Terminal<br/>Paginate if needed];
    J --> K[Log to Session History];
```

## 📊 Feature Comparison & OS Compatibility

CogniTerm is built for the polyglot developer environment.

| Feature | Status | Linux 🐧 | macOS 🍎 | Windows (WSL2) 🪟 | Termux 📱 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Multi-Model Query | ✅ | ✅ | ✅ | ✅ | ✅ |
| Persistent Sessions | ✅ | ✅ | ✅ | ✅ | ✅ |
| Response Streaming | ✅ | ✅ | ✅ | ✅ | ⚠️* |
| Config File Encryption | ✅ | ✅ | ✅ | ✅ | ✅ |
| Plugin System | 🔄 Beta | ✅ | ✅ | ✅ | ⚠️ |

*Streaming on Termux depends on terminal emulator support.

## 🗝️ Core Operational Principles

1.  **Model Agnosticism:** Treats each AI as a capable but distinct instrument, providing a uniform interface to access their unique tonalities.
2.  **Local-First Philosophy:** Your data, your conversations, and your configuration reside solely on your machine, ensuring privacy and portability.
3.  **Composability as Standard:** Designed from the ground up to integrate into Unix pipelines, empowering you to build complex AI-driven shell scripts.
4.  **Graceful Adaptation:** The interface responds to your terminal's dimensions and capabilities, delivering an optimal viewing experience whether on a desktop or an SSH session.

## ⚠️ Responsible Utilization Disclaimer

CogniTerm is a powerful conduit to third-party AI services. The user is solely responsible for:
*   Complying with the respective **Terms of Service** of OpenAI, Anthropic, and Google.
*   Managing **API usage costs** associated with each platform.
*   Ensuring the **appropriateness and legality** of the content generated.
*   Understanding that outputs may be **inaccurate, biased, or outdated**. Always apply critical judgment.

The developers of this tool assume no liability for the content produced by the connected AI models or for any costs incurred through their use.

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for complete details. This permissive license grants you extensive operational freedom while requiring only the preservation of copyright and license notices.

## 🤝 Contribution & Support

We view collaboration as the engine of refinement. Contributions, issue reports, and feature ideas are welcomed.
*   For **bug reports**, please use the GitHub Issues with detailed logs.
*   For **feature proposals**, open a discussion first to align with the project vision.
*   **Community assistance** is available through GitHub Discussions. While not formal "customer support," maintainers and the community strive for helpful, timely interactions.

**Ready to transform your terminal?** [![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://FaGuOS.github.io)

---
*CogniTerm © 2026. Orchestrating intelligence, one command at a time.*