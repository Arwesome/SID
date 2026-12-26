# System requirements

Requirements are release-dependent. Always check the requirements listed in the exact release notes before installing.

## General platform

- Windows desktop environment.
- A CPU-capable system for supported local inference.
- Compatible CUDA hardware may provide inference acceleration; CUDA is optional and is not required for the general CPU workflow.

## Storage

The storage requirements are divided between the SID installer and the AI model:

**SID Installer**
- 8 GB available disk space: minimum.
- 10 GB available disk space: recommended.

**AI Models (GGUF)**
- 4 GB available disk space: minimum.
- 12 GB available disk space: recommended.

Actual model storage requirements depend on the selected model, parameter count, quantization, context length, and other configuration settings. Larger models and higher-performance configurations may require substantially more storage.
## Models and hardware

SID supports compatible GGUF models. Model compatibility and practical performance depend on the model architecture, quantization, available memory, CPU/GPU, and runtime configuration.

These are general planning notes, not a guarantee that every model will run on every computer.
