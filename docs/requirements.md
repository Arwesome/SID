# System requirements

Requirements are release-dependent. Always check the requirements listed in the exact release notes before installing.

## General platform

- Windows desktop environment.
- A CPU-capable system for supported local inference.
- Compatible CUDA hardware may provide inference acceleration; CUDA is optional and is not required for the general CPU workflow.

## Storage

The current project planning baseline is:
- 8 GB available disk space: minimum.
- 16 GB available disk space: recommended.

Actual storage needs depend on the selected model, model quantization, runtime, and downloaded assets. Model files may require substantially more space.

## Models and hardware

SID supports compatible GGUF models. Model compatibility and practical performance depend on the model architecture, quantization, available memory, CPU/GPU, and runtime configuration.

These are general planning notes, not a guarantee that every model will run on every computer.
