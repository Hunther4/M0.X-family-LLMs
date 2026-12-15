# M0.X-family-LLMs

Modelos de lenguaje *decoder-only* escritos desde cero en PyTorch, orientados a español / Latam y entrenados en local sobre AMD ROCm.

## Modelos

| Variante | Parámetros | Configuración | Contexto / Vocab |
| :--- | :--- | :--- | :--- |
| **M0.1** | ~99.7M (base) / ~160M (8 expertos) | 12 capas (2 densas + 10 MoE), `d_model=640`, `n_heads=10`, 4 expertos ruteados + 1 compartido (`top-1`) | 32,768 / 16,384 BPE |
| **M0.1-Mini** | ~69.6M | 2 expertos ruteados + 1 compartido (`top-1`), derivado de M0.1 vía `scripts/utils/create_m01_mini.py` | 32,768 / 16,384 BPE |

## Qué incluye

- **Atención y arquitectura (`src/transformer/`):** Multi-head Latent Attention (MLA, `kv_c_dim=128`, `rope_dim=16`), Cross-Layer KV Reuse (`kv_sharing_interval=2`), Partial RoPE (`0.25`), `RMSNorm` en FP32, SwiGLU con *clamping* (`10.0`) y MoE con experto compartido + ruteo `sqrtsoftplus`.
- **Kernels (`src/kernel/`):** implementaciones propias para atención, `rms_norm`, `rope`, `swiglu`, `fused_ffn`, `fused_cross_entropy` y `newton_schulz`.
- **Entrenamiento (`src/engine_v2/` y `src/training/`):** motor con máquina de estados, checkpoints asíncronos con verificación SHA256, recuperación ante NaN/Inf, optimizador `hybrid_muon` + AdamW y scheduler `wsd` / Cosine.
- **Inferencia:** `PromptPrefixCache` (LRU) para reutilizar estado KV entre prefijos compartidos.
- **Hardware probado:** AMD Radeon RX 9060 XT (16 GB, `gfx1200`, ROCm 6.3 en WSL2/Ubuntu).

## Estructura

```text
M0.X-family-LLMs/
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

# Preentrenamiento
python -m src.training.train --batch-size 4 --max-steps 1000

# SFT (Hybrid Muon + WSD)
python -m scripts.training.train_sft --optimizer hybrid_muon --scheduler wsd --max-steps 200
```

Más detalles de arquitectura, argumentos CLI y ejemplos en [models/m01-transformer/README.md](./models/m01-transformer/README.md).
