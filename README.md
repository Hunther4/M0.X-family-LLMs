<p align="center">
  <img src="./assets/banner.svg" alt="M0.X-family-LLMs" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PYTORCH-FROM%20SCRATCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/ARCH-MLA%20%2B%20MoE-6366F1?style=for-the-badge" alt="MLA + MoE" />
  <img src="https://img.shields.io/badge/M0.1--MINI-69.6M%20%7C%20STEP%207684-22C55E?style=for-the-badge" alt="M0.1-Mini" />
  <img src="https://img.shields.io/badge/M0.1-99.7M%20%7C%20INIT-F59E0B?style=for-the-badge" alt="M0.1" />
  <img src="https://img.shields.io/badge/AMD%20ROCm-RX%209060%20XT-ED1C24?style=for-the-badge&logo=amd&logoColor=white" alt="AMD ROCm" />
  <img src="https://img.shields.io/badge/LICENSE-MIT-0EA5E9?style=for-the-badge" alt="MIT License" />
</p>

Modelos de lenguaje *decoder-only* escritos desde cero en PyTorch, orientados a español / Latam y pensados para entrenar e inferir en local sobre hardware AMD.

## Estado real y Benchmarks (CPU · PyTorch base)

Medido en **AMD Ryzen 5 7600X (stock)** con `scripts/evaluation/benchmark_inference.py` en **PyTorch 2.15 base (FP32, sin GGUF ni cuantización)**, *greedy decoding*, 32 tokens generados, 2 repeticiones por prompt (`outputs_match=true` con `PromptPrefixCache`):

| Modelo | Parámetros | Estado actual | Generación (uncached / cached) | Prefill p50 (uncached / cached) | Decode p50 (32 tok) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **M0.1-Mini** | ~69.6M | Entrenado hasta **step 7,684** · **loss 2.36** (12.36M tok en corrida SFT) | **34.6** / **39.2 tok/s** (+13.2%) | **34.1 ms** / **16.5 ms** | **785 ms** (~40.8 tok/s) |
| **M0.1** | ~99.7M | **Step 0** (arquitectura y checkpoint base listos, preentrenamiento pendiente) | **31.0** / **33.5 tok/s** (+8.1%) | **45.1 ms** / **22.0 ms** | **914 ms** (~35.0 tok/s) |

## Arquitectura

<p align="center">
  <img src="./assets/architecture.svg" alt="M0.X Architecture Pipeline" width="100%" />
</p>

## Qué incluye

- **Atención y arquitectura (`src/transformer/`):** Multi-head Latent Attention (MLA, `kv_c_dim=128`, `rope_dim=16`), Cross-Layer KV Reuse (`kv_sharing_interval=2`), Partial RoPE (`0.25`), `RMSNorm` en FP32, SwiGLU con *clamping* (`10.0`) y MoE con experto compartido + ruteo `sqrtsoftplus`.
- **Kernels (`src/kernel/`):** implementaciones propias para atención, `rms_norm`, `rope`, `swiglu`, `fused_ffn`, `fused_cross_entropy` y `newton_schulz`.
- **Entrenamiento (`src/engine_v2/` y `src/training/`):** motor con máquina de estados, checkpoints asíncronos con verificación SHA256, recuperación ante NaN/Inf, optimizador `hybrid_muon` + AdamW y scheduler `wsd` / Cosine.
- **Inferencia:** `PromptPrefixCache` (LRU) para reutilizar estado KV entre prefijos compartidos.

## Estructura

```text
M0.X-family-LLMs/
├── assets/                   # Banner y diagrama de arquitectura del README
├── models/m01-transformer/   # Código, configs, scripts y tests de M0.1 / M0.1-Mini
├── docs/                     # Bitácoras de sesiones de entrenamiento
├── runs/                     # Métricas y perfiles de corridas (checkpoints ignorados)
└── artifacts/                # Resultados de evaluación
```

## Uso rápido

Todo se ejecuta desde `models/m01-transformer/`:

```bash
cd models/m01-transformer

# Dependencias (CPU/CUDA o ROCm)
pip install -r requirements.txt
# pip install -r requirements-rocm-lock.txt

# Tests
python -m pytest tests/ -q

# Benchmark de inferencia (prefill / decode / PromptPrefixCache)
python -m scripts.evaluation.benchmark_inference \
  --checkpoint runs/m01_mini_latam_alineado/checkpoints/checkpoint.pt \
  --tokenizer data/tokenizers/tokenizer.json \
  --prompt "Explica brevemente que es un procesador:" \
  --max-len 32 --mode compare

# Preentrenamiento / SFT
python -m src.training.train --batch-size 4 --max-steps 1000
python -m scripts.training.train_sft --optimizer hybrid_muon --scheduler wsd --max-steps 200
```

Más detalles de arquitectura, argumentos CLI y ejemplos en [models/m01-transformer/README.md](./models/m01-transformer/README.md).
