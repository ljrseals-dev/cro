# CRO Asset Tool Evaluation — Completed Discovery Pass

Date: 2026-12-31
Target: `ljrseals-dev/game-engine-file-links`
Status: source-anchored discovery; no external code executed and no dependencies installed.

## Evaluation protocol

For each candidate, CRO must keep the following distinct:
- **Observed facts:** directly supported by repository documentation or license files.
- **Analysis:** practical relevance to the asset pipeline.
- **Unknowns:** unverified runtime behavior, version compatibility, model/data rights, provenance, performance and security.
- **Decision:** candidate_review, research_only, restricted_review_required, rejected, or approved_for_pilot.

## Discovery findings

| Candidate | Observed facts | Analysis | Unknowns / required falsification | Decision |
|---|---|---|---|---|
| OpenGameKit — https://github.com/selimagirel/OpenGameKit | Upstream describes local-first 2D asset studios, CLI/SDK and optional MCP. README says MIT for software and separates supplied character artwork rights with third-party notices. | Strong candidate for 2D procedural asset discovery and export fixtures. | Pin commit; inspect notices and every preset/art/audio license; run CLI only in disposable offline sandbox; validate deterministic output and schema. | candidate_review |
| TsubuNova — https://github.com/HarukiExplorer/tsubunova | Upstream describes offline browser VFX editing, particle/shader composition and PNG flipbook/engine exports; lists MIT and dependency/sound notices. | Strong VFX authoring candidate; its PNG output provides a low-coupling first integration boundary. | Pin release/commit; inspect dependencies/notices; test alpha, frame order, dimensions, frame timing, color space and export reproducibility. | candidate_review |
| three.quarks — https://github.com/Alchemist0823/three.quarks | Upstream describes a TypeScript Three.js particle runtime, WebGL/WebGPU renderers and MIT license. | Relevant to web game runtime and visual preview, not automatically reusable by native or Dreamcast targets. | Pin Three.js/package versions; validate WebGPU fallback, deterministic simulation, import/export and performance on supported browsers. | candidate_review |
| Pixelorama — https://github.com/Orama-Interactive/Pixelorama | Upstream describes pixel-art/sprite/tile/animation authoring, CLI export and MIT license. | Useful as an external authoring tool; pipeline should ingest exported artifacts, not depend on editor internals. | Pin release; test batch exports and metadata preservation; inspect extensions and bundled resources. | candidate_review |
| UniRig — https://github.com/VAST-AI-Research/UniRig | Main repo lists MIT; README documents Python/PyTorch/CUDA dependencies and a minimum 8 GB VRAM generation requirement. | Potential optional workstation-side character rigging stage. | Audit nested component licenses, checkpoint/data terms, dependency supply chain, offline setup, reproducibility and model quality on representative assets. | research_only |
| Hunyuan3D-2 — https://github.com/Tencent-Hunyuan/Hunyuan3D-2 | Upstream NOTICE identifies Tencent Hunyuan 3D 2.0 Community License and third-party components; published license defines a territory excluding EU, UK and South Korea. | Potential 3D generation research source, but license is not equivalent to MIT/Apache and imposes scope conditions. | Legal review of current agreement, acceptable-use policy, territory, outputs/derivatives, redistribution notices, model weights and third-party terms. | restricted_review_required |

## CRO learning ledger

### What is established
- 2D authoring and procedural generation are the lowest-friction pilot area.
- PNG flipbooks and conventional image/sprite exports provide a safer initial interchange boundary than importing external editor code.
- A browser VFX runtime is not evidence of native engine compatibility.
- A software license does not automatically cover model weights, datasets, bundled artwork, sounds, fonts or generated outputs.
- Hashes identify bytes; they do not establish authorship, ownership, safety or truth.

### What remains unproven
- Reproducible outputs from any candidate at a pinned commit.
- Compatibility with Unrealistic Engine, KallistiOS/SH-4, Godot, Unity or any production game target.
- Legal clearance for commercial redistribution of candidate-generated assets.
- Safe operation of optional MCP servers, plugins, converters or model code.
- Performance and memory suitability on constrained targets.

## Next falsification tasks

1. Select one 2D export fixture from Pixelorama and one from OpenGameKit; preserve source project and output hashes.
2. Select one TsubuNova PNG flipbook; verify alpha, frame ordering, dimensions and timing using an independent parser.
3. Run all selected tools only in a disposable, network-denied environment with pinned dependencies.
4. Create adapter-specific acceptance tests before setting any engine compatibility field to verified.
5. Require human approval before any external asset or dependency is promoted to approved.

## Stop conditions

Stop and record `INSUFFICIENT_EVIDENCE` if the exact commit, applicable license, model/data rights, artifact hash, dependency lock, or reproducible test evidence is missing. Do not install or execute a candidate solely because it appears in this discovery list.
