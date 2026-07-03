# Prerequisites for QULT

The following tools and libraries are prerequisites for the QULT project. It is recommended to install them locally or in a virtual environment rather than packaging them directly inside the repository to keep the repository lightweight and avoid platform-specific dependency issues.

## Current Installation Status on Host Machine

- **Ollama**: Installed (Found in `C:\Users\TrevorKoch\AppData\Local\Programs\Ollama\ollama.exe`)
- **Hermes-Agent**: Installed (Version 0.16.0)
- **Langchain**: Not installed
- **Autogen**: Not installed (Package name: `pyautogen`)

## Installation Instructions

For the missing Python dependencies (`langchain` and `autogen`), you can install them using pip:

```bash
pip install langchain pyautogen
```

Make sure that `ollama` is running as a background service when utilizing the local LLMs.
