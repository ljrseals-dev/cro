# CRO — Expanded Asset Tool Evaluation and Restrictions

**Review date:** 2026-12-31  
**Target:** `ljrseals-dev/game-engine-file-links`  
**Status:** Discovery/evaluation only. No candidate is approved for production integration.

## Decision vocabulary

- `candidate_review`: controlled evaluation only; not approved dependency.
- `research_only`: isolated research only; excluded from default pipeline.
- `restricted_review_required`: blocked pending license/compliance review.
- `reference_only`: architecture/interoperability reference, not an asset-pipeline dependency.
- `INSUFFICIENT_EVIDENCE`: stop when required source, rights, provenance or test evidence is missing.

## Candidate ledger

| Project and source | Observed purpose / license evidence | CRO analysis and falsification | Decision |
|---|---|---|---|
| [OpenGameKit](https://github.com/selimagirel/OpenGameKit) | Local-first 2D sprites, tiles, effects and sound; MIT software, separate artwork/third-party notices. | Ingest outputs, not editor internals. Audit every preset, artwork and sound right; test deterministic exports and metadata. | `candidate_review` |
| [Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | Pixel-art, sprites, tiles and animation; MIT. | Test sprite-sheet dimensions, frame order, alpha, palette, timing and batch exports. | `candidate_review` |
| [LDtk](https://github.com/deepnight/ldtk) | 2D level editor and structured level data; MIT. | Validate JSON, layers, entities, tilesets and coordinates using pinned fixtures. | `candidate_review` |
| [AssetFurnace](https://github.com/Bingeljell/image-to-3dlab) | Image/text-to-3D and GLB/rigging workflows; Apache-2.0 application, separate backend/model/data terms. | Study GLB/provenance only. Pin source; inventory backends, encoders and weights; inspect installer; no execution or weight download. Hunyuan backend remains separately restricted. | `research_only` |
| [Blockbench](https://github.com/JannisX11/blockbench) | Low-poly modeling and animation; GPL-3.0-or-later. | Evaluate exports as external inputs; review copyleft obligations before source integration and inspect third-party resources. | `candidate_review` |
| [UniRig](https://github.com/VAST-AI-Research/UniRig) | Automated rigging research; MIT repository, separate checkpoint/data/dependency rights. | Evaluate code, checkpoints and datasets separately; test reproducibility, rig quality and hardware needs. | `research_only` |
| [Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) | 3D generation under Tencent Hunyuan 3D 2.0 Community License. Published territory excludes EU, UK and South Korea; use/distribution conditions apply. | No default enablement, weight download or output distribution pending exact license, territory, acceptable-use, output and notice review. | `restricted_review_required` |
| [TsubuNova](https://github.com/HarukiExplorer/tsubunova) | Offline browser VFX editor; MIT; PNG flipbook and engine exports. | First VFX interchange pilot. Test alpha, frame order, dimensions, timing, color space and reproducibility. | `candidate_review` |
| [Eteru VFX](https://github.com/SunneV/Eteru-ThreeJS-VFX) | Three.js/WebGL 2 VFX; Apache-2.0. | Pin version; inspect presets/resources and dependencies; validate shader atlases, images and runtime modules independently. | `candidate_review` |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | TypeScript Three.js particle runtime; MIT. | Web preview/runtime only; test version compatibility and deterministic simulation. Native compatibility is not implied. | `candidate_review` |
| [Godot](https://github.com/godotengine/godot) | 2D/3D engine; MIT. | Pinned import/export reference; require actual target tests. | `reference_only` |
| [Phaser](https://github.com/phaserjs/phaser) | HTML5 framework; MIT. | Browser target for sprite, tile, audio and visual regression fixtures. | `reference_only` |
| [Bevy](https://github.com/bevyengine/bevy) | Rust ECS engine; generally MIT/Apache-2.0 with exceptions and separately licensed assets. | Review crate and example-asset terms; do not infer C++17/SH-4 compatibility. | `reference_only` |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | Web 3D engine; Apache-2.0. | glTF/material/texture/animation reference; pin packages and test imports. | `reference_only` |
| [Rapier](https://github.com/dimforge/rapier) | Rust physics; Apache-2.0. | Architecture reference only; no drop-in C++ or KallistiOS claim. | `reference_only` |
| [Jolt Physics](https://github.com/jrouwe/JoltPhysics) | C++ physics; MIT. | Desktop reference; measure compiler, threading, memory and SH-4 feasibility before integration. | `reference_only` |
| [Godot MCP](https://github.com/Coding-Solo/godot-mcp) | MIT MCP bridge for Godot project/editor operations. | Project launch is code execution; require approval, confinement, disposable fixtures, logs and rollback. | `research_only` |
| [Unity MCP](https://github.com/CoplayDev/unity-mcp) | MIT Unity Editor bridge for assets, scenes, scripts and tests. | Editor writes/execution require least privilege, approval, confinement, audit and rollback. | `research_only` |
| [Blender MCP](https://github.com/ahujasid/mcp-for-blender) | Blender MCP add-on/server; GPL-3.0. | Review code, transport, permissions and copyleft implications before isolated test/source integration. | `research_only` |
| [Playwright](https://github.com/microsoft/playwright) | Browser automation; Apache-2.0. | Evaluate deterministic browser-game smoke, UI and screenshot regression tests. | `candidate_review` |
| [Tone.js](https://github.com/Tonejs/Tone.js) | Web Audio synthesis; MIT. | Test offline rendering and sample rate, bit depth, channels and source-sample rights. | `candidate_review` |
| [Colyseus](https://github.com/colyseus/colyseus) | Multiplayer framework; MIT. | Separate game-service/security work order; not asset ingestion. | `reference_only` |
| [Nakama](https://github.com/heroiclabs/nakama) | Game backend; Apache-2.0. | Separate backend/auth/storage/deployment/security review; not asset ingestion. | `reference_only` |

## Restricted and research-only rules

### Hunyuan3D-2 and Hunyuan-derived backends
The Hunyuan 3D 2.0 Community License is not MIT/Apache. Published terms define a territory excluding the EU, UK and South Korea and impose use/distribution and notice conditions, including restrictions relating to use of outputs to improve other AI models.

- Keep Hunyuan3D-2 at `restricted_review_required`.
- Keep Hunyuan backends in AssetFurnace restricted until separately reviewed.
- Do not fetch weights or execute the backend during discovery.
- Do not treat AssetFurnace's Apache-2.0 application license as replacing the Hunyuan license.
- Require review of exact model version, territory, acceptable-use policy, output/derivative terms and distribution obligations.

This is a license-specific restriction assessment, not a claim that every use is prohibited everywhere.

### AssetFurnace — research only
Apache-2.0 applies to application source, not automatically to every model, encoder, dataset or output. Keep the whole application at `research_only` until each backend has immutable version anchors, rights records, artifact hashes, dependency review, hardware/offline requirements and reproducibility evidence. Its Hunyuan backend remains restricted.

### UniRig — research only
MIT code licensing does not establish checkpoint, dataset or nested dependency rights. Audit these independently. Do not infer that successor projects inherit the same terms.

### Godot MCP, Unity MCP and Blender MCP — research only
These integrations can cross from metadata inspection into project writes or code execution. Require project-root confinement, explicit write/execute approval, network denial by default, auditable calls and rollback. If permissions cannot be established, fail closed.

## Falsification plan

### Phase A — 2D interchange
1. Pin Pixelorama and OpenGameKit.
2. Use rights-cleared fixtures.
3. Export sprite sheets, frames, tile data and supported audio.
4. Compare repeated exports.
5. Verify alpha, dimensions, frame order, palette, metadata and hashes.
6. Reject assets with unknown source or rights.

### Phase B — VFX
1. Pin TsubuNova and Eteru.
2. Preserve source projects and export settings.
3. Validate flipbook alpha, order, dimensions, color space and timing.
4. Test shader atlases and modules in an isolated browser harness.
5. Record browser/WebGL/dependency versions.
6. Do not equate Three.js support with native-engine support.

### Phase C — 3D and rigging
1. Inspect GLB using a rights-cleared existing fixture.
2. Validate mesh, UV, texture, material, skeleton and animation data.
3. Study AssetFurnace provenance without running installers or downloading weights.
4. Review UniRig checkpoints/data separately from code.
5. Do not enable Hunyuan backends before restricted-license clearance.

### Phase D — engines and physics
1. Define pinned import/export tests for Godot, Phaser, Bevy and Babylon.js.
2. Keep Rapier and Jolt as separate feasibility studies.
3. Require measured compile, memory, runtime and test evidence for each target.
4. Do not claim Unrealistic Engine or Dreamcast/KallistiOS compatibility from support for other engines.

### Phase E — MCP security
1. Inspect server/add-on source before execution.
2. Use disposable projects and isolated environments.
3. Deny network by default.
4. Require approval for writes, scripts, installs and builds.
5. Record permissions, changed files and rollback.
6. Fail closed when actual permissions are unknown.

### Phase F — testing and services
1. Evaluate Playwright for deterministic browser-game tests.
2. Evaluate Tone.js for offline audio rendering.
3. Keep Colyseus and Nakama in a separate services work order.

## Promotion evidence

Require canonical URL, immutable commit, release version, dependency lock, artifact/weight SHA-256, separate software/model/dataset/asset rights, provenance, installer/network/execution review, reproducible format tests, target-specific import/export evidence, failure records and human approval.

A hash proves byte identity, not authorship, ownership, permission, authenticity or safety.

## Stop conditions

Record `INSUFFICIENT_EVIDENCE` and stop if exact source, pinned commit, applicable license, provenance, artifact hashes, dependency review, reproducible tests or explicit privileged-action permissions are missing. Unknown license status never becomes commercial-use approval.

## Execution record

- External repositories cloned: none.
- External scripts/installers/MCP servers executed: none.
- Model weights/datasets downloaded: none.
- Assets imported into target engines: none.
- New adapters implemented in this evaluation: none.
- Runtime tests: NOT RUN.
- Legal clearance: NOT RUN.
- Compatibility claims: not established.
- Promotion approvals: none.

Recommended next milestone: a small reproducible 2D/VFX import pilot using rights-cleared OpenGameKit, Pixelorama and TsubuNova fixtures. Keep restricted and research-only projects out of the default path.

## 2D/VFX pilot implementation update — 2026-12-31

Game Engine File Links added a bounded inventory-preflight pilot on `feat/cro-asset-intelligence-pipeline`:

- `tests/test_asset_pipeline.py`: synthetic PNG-signature sequence fixtures check lexicographic path ordering, SHA-256 values, source-byte preservation, unknown license defaults, unassessed engine compatibility and no-network/no-extraction/no-execution policy flags.
- GIF-signature fixture confirms classification only and asserts that frame-count and timing metadata are not claimed.
- `asset-pipeline/2D-VFX-INTERCHANGE-PILOT.md`: records scope, explicit exclusions and acceptance gates for real format decoding and engine interchange.
- `asset-pipeline/README.md`: links the pilot preflight.

**Evidence boundary:** these are synthetic signature fixtures, not fully decoded PNG/GIF files or cleared production assets. Alpha, dimensions, color space, animation frame order/timing, conversion fidelity and engine import/export are NOT TESTED. Runtime tests were NOT RUN in the authoring session; GitHub Actions `Asset Pipeline Tests` run #8 completed successfully (run ID `52932139135`; job `unit-tests` passed). No third-party tools, assets, dependencies, models or MCP servers were installed or executed. No rights or compatibility promotion is granted.

Next CRO experiment: once CI executes the preflight suite, advance to rights-cleared, immutable, valid image fixtures and a pinned decoder. Require explicit assertions for alpha, dimensions, color space, sequence ordering and per-frame timing before any converter or engine adapter is promoted.