# CRO — Consolidated External Game-Development Tool Evaluation

Date: 2026-12-31
Target registry: `ljrseals-dev/game-engine-file-links`
Evaluation artifact: source-anchored discovery and triage; no third-party code executed, no packages installed, no models downloaded.

## 1. Decision vocabulary

- `candidate_review`: strongest near-term candidate; still needs pinned source, license, security and reproducibility checks.
- `research_only`: retain for learning/reference; not approved for integration or execution.
- `restricted_review_required`: explicit legal/security review is a hard prerequisite.
- `not_admitted_unverified`: identity or evidence is insufficient; do not add as an actionable link.
- `approved_for_pilot`: requires a separate human approval and successful evidence-backed pilot; none assigned in this evaluation.

## 2. Priority candidates

### OpenGameKit — candidate_review
Source: https://github.com/selimagirel/OpenGameKit
Observed: upstream describes local-first pixel-art/retro asset tools and an MIT software license. It explicitly separates supplied character artwork rights and points to third-party notices.
Analysis: strong candidate for procedural sprites, effects, UI, tiles and sound assets.
Unknowns: immutable commit, preset-level rights, artwork/audio notices, CLI/SDK dependency tree, deterministic output, generated asset provenance.
Falsification: pin commit; inspect notices and all asset licenses; run only in a disposable offline sandbox; generate fixture set twice and compare manifests/output hashes.

### TsubuNova — candidate_review
Source: https://github.com/HarukiExplorer/tsubunova
Observed: upstream describes offline browser-based VFX editing, particles/shaders, JSON projects and transparent PNG flipbook/engine exports.
Analysis: strong candidate because PNG flipbooks provide a simple interchange boundary without importing editor internals.
Unknowns: current exact release license, full dependency notices, sound credits, export determinism, frame timing/alpha/color-space behavior.
Falsification: pin release; independently parse exported PNG sequence; verify alpha, dimensions, frame ordering, timing and reproducibility.

### Pixelorama — candidate_review
Source: https://github.com/Orama-Interactive/Pixelorama
Observed: upstream describes sprite, tile and animation authoring, CLI/batch export, metadata and MIT software license.
Analysis: strong candidate for 2D authoring and export fixtures.
Unknowns: pinned release compatibility, extension rights, bundled resources and preservation of layer/frame metadata.
Falsification: pin release; create a minimal sprite/tile fixture; export twice; compare dimensions, alpha, metadata and hashes.

### three.quarks — candidate_review
Source: https://github.com/Alchemist0823/three.quarks
Observed: upstream documents a TypeScript Three.js particle runtime and MIT licensing. A separate three.quarks-editor repository is archived.
Analysis: useful for browser VFX preview/runtime, not automatically a native C++ or Dreamcast effect system.
Unknowns: current package release, Three.js peer-version compatibility, WebGPU maturity, deterministic simulation, performance and current editor support.
Falsification: pin package and Three.js versions; test WebGL path first; test WebGPU separately; profile and record unsupported features.

### Playwright — candidate_review
Source: https://github.com/microsoft/playwright
Observed: browser automation/test framework.
Analysis: useful for visual regression, editor UI smoke tests and deterministic web-preview workflows.
Unknowns: runner/browser versions, OS support, screenshot stability, GPU/browser configuration and artifact retention.
Falsification: pin package and browser binaries; create a minimal local-only preview test; record browser versions and screenshot baselines.

## 3. Research-only leads

### UniRig — research_only
Source: https://github.com/VAST-AI-Research/UniRig
Observed: main repository lists MIT; README describes automated rigging, a CUDA-enabled GPU with at least 8 GB VRAM for generation, and names SkinTokens as successor work.
Analysis: possible optional workstation-side rigging stage; unsuitable as a mandatory portable or Dreamcast dependency.
Unknowns: checkpoint license, datasets, nested code licenses, dependency supply chain, reproducibility, offline model availability and output rights.
Falsification: inspect each model/checkpoint card and nested license; pin weights and dependencies; run only on an approved workstation sandbox; evaluate representative mesh topology and rig quality.

### Blockbench — research_only
Source: https://github.com/JannisX11/blockbench
Observed: low-poly 3D editor with standardized exports and plugin ecosystem.
Analysis: useful manual authoring path for low-poly and pixel-textured assets.
Unknowns: plugin rights, output metadata, exact interchange format coverage and export reproducibility.
Falsification: pin release; export a controlled GLB/OBJ fixture; compare transforms, materials, UVs and texture references.

### LDtk — research_only
Source: https://github.com/deepnight/ldtk
Analysis: possible 2D level authoring source. Validate exported schema, world-coordinate conventions, tileset metadata and target importer before integration.
Unknowns: pinned version, extensions, license notices and compatibility with current engine level format.

### Blender / glTF-Transform — research_only
Sources: https://github.com/blender/blender and https://github.com/donmccurdy/glTF-Transform
Analysis: useful desktop-side 3D authoring and deterministic conversion path. Keep converters isolated, pin codecs and validate every output against a known fixture.
Unknowns: exact release pair, optional codec licenses, glTF extensions, color-space/texture behavior and native target importer coverage.

### Engine alternatives — research_only
Sources: Godot https://github.com/godotengine/godot ; Phaser https://github.com/phaserjs/phaser ; Bevy https://github.com/bevyengine/bevy ; Babylon.js https://github.com/BabylonJS/Babylon.js ; Three.js https://github.com/mrdoob/three.js ; PixiJS https://github.com/pixijs/pixijs ; PlayCanvas https://github.com/playcanvas/engine ; Flax https://github.com/FlaxEngine/FlaxEngine ; Murder https://github.com/isadorasophia/murder ; Kaiju https://github.com/KaijuEngine/kaiju
Analysis: mutually distinct runtime choices or frameworks. Do not combine them by default. For the existing Unrealistic Engine, use only as external reference or optional web-preview targets until a deliberate adapter architecture is approved.
Unknowns: exact versions, supported platforms, licenses, build reproducibility and target-specific capability.

### Physics, effects, audio and multiplayer — research_only
Sources: Rapier https://github.com/dimforge/rapier ; Jolt https://github.com/jrouwe/JoltPhysics ; postprocessing https://github.com/pmndrs/postprocessing ; Tone.js https://github.com/Tonejs/Tone.js ; ZzFX https://github.com/KilledByAPixel/ZzFX ; Colyseus https://github.com/colyseus/colyseus ; Nakama https://github.com/heroiclabs/nakama
Analysis: optional subsystem candidates, not one mandatory stack. Rapier TypeScript is web-specific; Jolt is a native C++ candidate; postprocessing is Three.js/web-specific. Audio and multiplayer choices must follow the target game architecture.
Unknowns: version/license, API compatibility, platform support, security, performance, deterministic behavior and server operation.

### MCP / agent tools — research_only
Sources: Godot MCP https://github.com/Coding-Solo/godot-mcp ; Unity MCP https://github.com/CoplayDev/unity-mcp ; Blender MCP https://github.com/ahujasid/mcp-for-blender ; shader-skills https://github.com/gokayfem/shader-skills ; Gamedev Agent Skills https://github.com/gamedev-skills/awesome-gamedev-agent-skills
Analysis: potentially useful authoring automation, but each server/skill is a privileged boundary.
Unknowns: exact tool permissions, file writes, shell execution, network access, authentication, prompt-injection resistance and safe-mode guarantees.
Falsification: inspect schemas and source; disable shell/network by default; test against disposable fixture project; require per-operation approval for destructive writes or code execution.

## 4. Restricted-review candidate

### Hunyuan3D-2 — restricted_review_required
Source: https://github.com/Tencent-Hunyuan/Hunyuan3D-2
Observed: upstream uses the Tencent Hunyuan 3D 2.0 Community License and NOTICE, not a permissive MIT/Apache license. The license defines Territory as worldwide excluding the European Union, United Kingdom and South Korea.
Analysis: potentially useful 3D-generation research, but rights are materially conditional. Do not distribute weights, integrate outputs into commercial products, or claim commercial clearance based only on the public repository.
Unknowns: current agreement version, acceptable-use policy, territory implications for the user's entities/users/distribution, derivative/output conditions, third-party notices and model-weight provenance.
Stop condition: no download, execution, integration, distribution or commercial-use recommendation until explicit legal review resolves applicable terms.

## 5. Unverified leads

- AssetFurnace: exact canonical repository URL and license not verified; no link invented; disposition `not_admitted_unverified`.
- Eteru VFX: exact canonical repository URL and license not verified; no link invented; disposition `not_admitted_unverified`.
- three.quarks-editor: repository exists but upstream says archived; keep as historical reference only, not a maintained integration candidate.

## 6. CRO learning conclusions

Established:
- 2D authoring and PNG/sprite interchange are the lowest-coupling initial pilot.
- VFX flipbooks allow an asset-only integration without importing the authoring tool or its runtime.
- Model weights, datasets, artwork, sounds, fonts and extensions can have rights separate from the main software license.
- A browser VFX runtime is not proof of native C++ or Dreamcast compatibility.
- Hashes identify bytes and do not prove ownership, safety or truth.
- MCP tools must be treated as privileged execution surfaces, not ordinary documentation.

Not established:
- Any candidate has been installed, run, compiled or security-audited.
- Any candidate-generated asset is cleared for commercial redistribution.
- Any candidate is compatible with Unrealistic Engine, KallistiOS/SH-4, Godot, Unity or another named production target.
- Any model's output quality, memory use or reproducibility has been independently benchmarked.

## 7. Next falsification sequence

1. Pixelorama sprite/tile fixture: pin release, export twice, compare frame metadata and hashes.
2. OpenGameKit fixture: pin commit, inspect notices and per-preset rights, export twice.
3. TsubuNova flipbook: pin release; independently validate alpha, dimensions, frame order, timing and color space.
4. glTF fixture: Blender export → glTF-Transform validation/optimization → independent GLB inspection.
5. Playwright local preview: pin browser/runtime and produce stable screenshot/functional tests.
6. Only after the above passes, propose a human-approved pilot and update compatibility evidence.

## 8. Stop conditions

Set `INSUFFICIENT_EVIDENCE` and stop if the exact commit, license, asset/model/data rights, dependency lock, artifact hash, sandbox boundary or reproducible test evidence is missing. Do not convert `research_only` or `restricted_review_required` into approval through catalog inclusion.
