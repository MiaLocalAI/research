# Technical Report 001 — Initial Local Inference

**MIA Local AI · Infrastructure and Performance Research**

**Reporting date:** December 7, 2026  
**Status:** Preliminary technical report  
**Platform:** NIMO Mini 395 4L

## 1. Objective

Establish a secure, functional local AI inference environment on consumer hardware and obtain preliminary performance measurements before introducing further architectural optimisations.

Our objective is not simply to maximise inference speed, but to establish a trustworthy, measurable and reproducible foundation for subsequent research.

## 2. Research Hardware

| Component | Specification |
|---|---|
| Computer | NIMO Mini 395 4L |
| Processor | AMD Ryzen AI Max+ 395 |
| CPU | 16 cores, 32 threads |
| GPU | AMD Radeon 8060S |
| Memory | 128GB unified LPDDR5X |
| Storage | 2TB SSD |
| Operating system | Ubuntu Linux |
| Inference backend | Vulkan |
| External GPU | None |

The workstation operates within our deliberate computing hardware budget ceiling of approximately $4,000.

## 3. Security Before Performance

Before executing the initial experimental model, we established a restricted environment for acquiring, verifying, compiling and testing AI software.

The process included:

- Source-code quarantine.
- Git repository integrity checks.
- Cryptographic source-commit signature verification.
- Compilation from a pinned source revision.
- Restricted build and execution environments.
- Network isolation during experimental inference.
- Read-only access to model files and inference executables.
- Process-level memory, CPU and execution limits.
- Restricted access to GPU devices.
- SHA-256 verification of downloaded model files.

These measures are intended to reduce exposure to supply-chain and runtime risks.

Cryptographic verification establishes file integrity and correspondence with published metadata. It does not independently establish that software or model files are safe.

The security architecture remains under development and is not presented as a complete security guarantee.

## 4. Inference Engine

The initial inference engine was compiled locally from the llama.cpp source repository with Vulkan acceleration enabled.

| Parameter | Configuration |
|---|---|
| Engine | llama.cpp |
| Build | b13021 |
| Source revision | 0c8a9726cb38c1136401241f965f21be0368a6fb |
| Backend | Vulkan |
| GPU | AMD Radeon 8060S |
| Execution environment | Bubblewrap with systemd resource controls |

The compiled inference engine successfully detected the integrated AMD GPU.

No dedicated external graphics card was required.

## 5. Experimental Model

| Parameter | Specification |
|---|---|
| Model | Qwen4-35B-A3B |
| Architecture | Mixture of Experts (MoE) |
| Total parameters | Approximately 35 billion |
| Active parameters | Approximately 3 billion per token |
| Quantisation | Q4_K_M |
| File format | GGUF |
| Distribution | Three GGUF files |
| Combined file size | Approximately 32.90 GB |
| Modalities tested | Text |

The model was acquired from the ggml-org Hugging Face repository.

All three downloaded files produced SHA-256 checksums matching the repository's published LFS metadata.

### Model File Integrity

| File | SHA-256 |
|---|---|
| Part 1 | `3541f3a49fa532033534566924d059f408365636fb0bb7e43743e3a1868e972c` |
| Part 2 | `5adee87dac6970b651dae0221d822f8ffbe99f3dbd49b9f654c750ae091a0634` |
| Part 3 | `70d8ede707bb6c36bdd91c3d728b76378e61a991177cdcc7b65bee70dde5f5e7` |

These hashes identify the exact model files used during initial testing.

## 6. Initial Inference Results

The model successfully loaded and generated responses within the restricted local execution environment.

The following measurements were reported by llama.cpp during initial interactive testing.

| Trial | Prompt processing (tokens/s) | Generation (tokens/s) |
|---|---:|---:|
| 1 | 69.3 | 47.0 |
| 2 | 141.1 | 47.1 |
| 3 | 69.0 | 48.0 |

The observed generation rate remained approximately 47–48 tokens per second across these initial interactions.

These measurements are preliminary observations rather than standardised benchmark results.

Prompt processing measurements should not be directly compared without accounting for prompt length, conversation history and cached context.

## 7. Initial Failure and Correction

During the first inference trials, the model produced incomplete responses.

The initial generation limit was set to 32 tokens. Because the model generates reasoning tokens before producing its final answer, this allowance was insufficient for completing some responses.

The generation allowance was subsequently increased to 512 tokens.

The model then successfully completed both its reasoning phase and final response.

This observation illustrates the importance of distinguishing reasoning-token consumption from visible answer length when configuring and evaluating reasoning models.

## 8. Preliminary Reasoning Exploration

Following initial inference testing, an exploratory series of 22 interactions was conducted.

These interactions investigated mathematical reasoning, linguistic reasoning, contextual recall, evidence evaluation and error correction.

Preliminary observations included:

- Strong mathematical and linguistic reasoning.
- Resistance to fabricated historical claims.
- Accurate contextual recall when explicitly requested.
- Inconsistent application of evidential reasoning principles.
- Initial resistance to acknowledging certain errors.
- Successful retrospective correction following guided reasoning.

These observations are qualitative and exploratory. They are not formal experimental findings.

In particular, correction within a conversation does not demonstrate durable learning or modification of model weights.

These observations contributed to the development of SM-002, our reasoning consistency experiment.

## 9. Limitations

This report does not establish:

- Standardised inference performance across different models.
- Sustained performance under extended workloads.
- Maximum usable context length.
- Energy efficiency.
- Thermal performance under prolonged inference.
- Performance relative to dedicated GPU systems.
- General reasoning accuracy.
- The effectiveness of external memory or reasoning architectures.
- Complete security of the inference environment.

Additional controlled measurements are required.

## 10. Planned Investigations

Subsequent technical research will investigate:

- Vulkan inference optimisation.
- Alternative inference backends.
- Quantisation and model-size comparisons.
- Prompt processing and context management.
- Memory bandwidth utilisation.
- Power consumption and thermal behaviour.
- Reasoning-token efficiency.
- External memory and reasoning architectures.
- Performance on substantially less expensive hardware.

The existing configuration will serve as an initial reference point for future optimisation experiments.

## 11. Conclusion

MIA Local AI has successfully established an initial restricted local inference environment on consumer-grade hardware.

A quantised 35-billion-parameter mixture-of-experts model has been executed locally, with preliminary generation speeds of approximately 47–48 tokens per second.

This represents an infrastructure milestone rather than a claim of novel inference performance.

Our next objective is to investigate how effectively this computational foundation can support more reliable, capable and accessible local artificial intelligence.

## Related Research

- [SM-001 — The Pepparani Test](../experiments/SM-001-Pepparani-Test.md)
- [SM-002 — Reasoning Consistency](../experiments/SM-002-Reasoning-Consistency.md)

## External Resources

- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Model repository](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF)
- [Bubblewrap](https://github.com/containers/bubblewrap)

---

MIA Local AI

**Build. Learn. Experiment. Share.**
