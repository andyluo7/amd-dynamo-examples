# AMD Dynamo Examples

Examples, Dockerfiles, and launch scripts for running [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)
disaggregated inference on AMD GPUs (MI355X, MI300X).

This repo is the external-facing companion to the upstream Dynamo project. The runtime lives
in `ai-dynamo/dynamo`; this repo contains only the AMD-specific container definitions,
launch scripts, and benchmark tooling needed to run it on ROCm hardware.

> **Note**: This is a personal staging repo. Production releases will move to the ROCm org.

## Hardware tested

| GPU | Architecture | ROCm | Status |
|-----|-------------|------|--------|
| MI355X | CDNA4 (gfx950) | 7.2.2 | ✅ Validated |
| MI300X | CDNA3 (gfx942) | 7.0+ | ✅ Validated |

## Structure

```
mi355x/
├── container/          # Dockerfiles for ROCm + vLLM + RIXL
├── examples/           # Aggregated and disaggregated launch scripts
│   ├── sglang/         # SGLang backend (agg + disagg)
│   └── vllm/           # vLLM backend (agg + disagg)
├── patches/            # Drop-in patches for host/container workarounds
│   └── fork-patches/   # Python staging patches (Mooncake, NIXL)
└── advanced/           # Benchmarks, sweeps, debug probes
    ├── benchmarks/     # Per-phase benchmark scripts
    ├── sweeps/         # Multi-phase end-to-end sweep scripts
    └── debug-probes/   # Low-level RDMA/ionic/NIXL diagnostic tools
```

## Quickstart

### Prerequisites

- SLURM cluster with AMD MI355X or MI300X nodes
- ROCm 7.0+ installed on compute nodes
- `podman` available (AAC1 / HPC clusters); or `docker` for cloud environments
- Pensando ionic NICs (for RDMA disaggregated mode on MI355X)

### Aggregated serving (single-node)

```bash
# SGLang backend — MiniMax-M2.5 FP8, TP=8 on 1x MI355X node (8 GPUs)
bash mi355x/examples/sglang/agg_rocm.sh

# vLLM backend
bash mi355x/examples/vllm/agg_rocm.sh
```

### Disaggregated prefill/decode (multi-node)

```bash
# SGLang backend — prefill node + decode node
bash mi355x/examples/sglang/disagg_rocm.sh

# vLLM + RIXL backend
bash mi355x/examples/vllm/disagg_rocm.sh
```

See [`mi355x/examples/README.md`](mi355x/examples/README.md) for full parameter reference.

## Container

The ROCm container is defined in [`mi355x/container/Dockerfile.rocm-vllm-rixl`](mi355x/container/Dockerfile.rocm-vllm-rixl).
It bundles ROCm, vLLM, RIXL, and Dynamo into a single image suitable for SLURM `podman run`.

Build:
```bash
podman build -f mi355x/container/Dockerfile.rocm-vllm-rixl -t dynamo-rocm:latest .
```

## Patches

[`mi355x/patches/`](mi355x/patches/) contains workarounds needed until upstream fixes land:

- **`ibv_ionic_compat.c`** — Pensando ionic NIC compatibility shim for `ibv_reg_dmabuf_mr`
- **`fork-patches/`** — Python staging patches for Mooncake and NIXL transport layers
  (temporary; superseded by [Mooncake #2225](https://github.com/kvcache-ai/Mooncake/pull/2225) once merged)

## Related upstream PRs

| PR | Repo | Status | Description |
|----|------|--------|-------------|
| [#9929](https://github.com/ai-dynamo/dynamo/pull/9929) | ai-dynamo/dynamo | Open | AMD/Py3.10 import compat (PR1) |
| [#2225](https://github.com/kvcache-ai/Mooncake/pull/2225) | kvcache-ai/Mooncake | Open | ROCm dmabuf MR registration |

## Advanced

See [`mi355x/advanced/README.md`](mi355x/advanced/README.md) for benchmark sweeps and debug probes.

## License

Apache 2.0 — same as upstream [ai-dynamo/dynamo](https://github.com/ai-dynamo/dynamo).
