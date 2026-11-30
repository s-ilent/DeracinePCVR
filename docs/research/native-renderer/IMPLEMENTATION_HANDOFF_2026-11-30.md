# Native PCVR renderer — implementation handoff (2026-11-30)

**Disposition:** pause recurring source audits; preserve branches and move to runtime integration. This is a documentation-only consolidation, not a new GPU experiment, merge or library selection benchmark.

## Sources and evidence

- Main observed: e2f981c40cba7c8490177c20c179cb3608cc1442 (untouched).
- Frozen source-audit foundation: [5f8e43294306afa2bb834d1a8066dafb329525ed](https://github.com/s-ilent/DeracinePCVR/commit/5f8e43294306afa2bb834d1a8066dafb329525ed), [foundation report](FOUNDATION_2026-11-23.md).
- NRI reviewed revision 06ff6f643777e72eda88bc6fb8d56267b85d872f. Plume 230c502dfe9c2e02a1ad4321b3e1ada46c45f876; NVRHI bf0bbd9b666a7297492beb1999a4ddc0dfded143.
- Separate host renderer from PS4 GNM/PM4 translation, shadPS4 GPU cache and presenter. Emulator is an execution/reference oracle only. No performance claims for native Déraciné or headset proof.
- Code reports below record actual workstation GPU results; later scheduled source reports are not GPU results. This handoff has not rerun the tests. Some branch inventory entries are indexed by name only, not re-audited or merged.

## Verified implementation lineage

The following ancestry was checked with GitHub comparisons. Each successor is strictly ahead, zero behind; increments +1/+1/+1/+4/+1. Use the newest tip as a candidate development baseline, not the docs-only foundation tip. Check exact code/test provenance before starting and do not cherry-pick already included fixes.

| Commit | Report | Result |
|---|---|---|
| 7047e90623faa6e8f04375d6c079c7ed1b86644a | [Harness](https://github.com/s-ilent/DeracinePCVR/blob/7047e90623faa6e8f04375d6c079c7ed1b86644a/docs/research/native-renderer/HARNESS_2026-11-24.md) | 5 tests, 68 assertions; GPU device adoption, external images, depth/stencil, sequential and multiview stereo |
| ed2abd3006c6dcb998e48b4e547a1eddb3e75b14 | [Semantic NRI backend](https://github.com/s-ilent/DeracinePCVR/blob/ed2abd3006c6dcb998e48b4e547a1eddb3e75b14/docs/research/native-renderer/SEMANTIC_NRI_BACKEND_2026-11-24.md) | 8 tests, 123 assertions; genuine indexed draw into external stereo image, red/blue centers, unchanged corner, surviving external image |
| 06bb1f061539e3b1ea52ac3d90e0a1c986e84e45 | [Lifetime hardening](https://github.com/s-ilent/DeracinePCVR/blob/06bb1f061539e3b1ea52ac3d90e0a1c986e84e45/docs/research/native-renderer/NRI_BACKEND_LIFETIME_HARDENING_2026-11-24.md) | 12 tests, 192 assertions; authoritative generation registry, recording retention, context pool |
| eb06ae8fc3bc0357c41a7623ab42e17e7a57b340 | [P0 corrections](https://github.com/s-ilent/DeracinePCVR/blob/eb06ae8fc3bc0357c41a7623ab42e17e7a57b340/docs/research/native-renderer/NRI_LIFETIME_P0_CORRECTIONS_2026-11-24.md) | 13 tests, 217 assertions; dependency destruction order and active recording ownership |
| 1c3067a614862bad6d53055bee2ba0a13d537783 | [Captured workload replay](https://github.com/s-ilent/DeracinePCVR/blob/1c3067a614862bad6d53055bee2ba0a13d537783/docs/research/native-renderer/DERACINE_CAPTURE_NRI_REPLAY_2026-11-24.md) | Déraciné-derived workloads with diagnostic substitutions; not original-shader execution |
| 9ccc4465c0ea7160f10c22da7550bfd7adee0949 | [Original shader findings](https://github.com/s-ilent/DeracinePCVR/blob/9ccc4465c0ea7160f10c22da7550bfd7adee0949/docs/research/native-renderer/ORIGINAL_SHADER_FINDINGS_2026-11-24.md) | Old SC-09H/RHI-01R identity checks and recovered translated shader modules; color-writing shaders lack geometry in that input set; vertex linkage and permutation identity not established by tape |

## Engineering contracts worth preserving

- **Identity and ownership:** generation-tagged resource handles; physical destruction waits for application ownership, recording/submission references and dependent views. Per-queue completion domains are independent. Recording owns byte-exact parameter snapshots; submission must transfer retained references without a gap. Do not treat completion as application destruction.
- **External images and OpenXR:** OpenXR owns swapchain images; host wrappers/views may not free them. Device/instance/queue adoption must satisfy the actual enabled feature/extension contract, not just physical-device support. Acquire/wait/render/release and queue submission ordering must be verified on a real session before claiming headset support.
- **Barriers:** track aspect/mip/layer state independently. Preserve layout, access, stage, queue and range. Latest [legacy fallback study](https://github.com/s-ilent/DeracinePCVR/commit/d84217f67f318ec34f58322c007040771c11aace) verifies range copying in pinned NRI but not equal stage precision; synchronization2 preferred when enabled. No need to implement legacy fallback refinements until required.
- **Stereo:** multiview and sequential stereo were proven in harness, but the early semantic NRI draw used separate per-eye outputs; do not equate the two. Pipeline identity distinguishes view masks. Latest [cache study](https://github.com/s-ilent/DeracinePCVR/commit/964999e769bcc85c8b11280590acbf0ac7241c61) establishes source-level viewMask equality, not runtime performance.
- **Shaders:** use exact effective permutation and interface, correct descriptor binding/array identities, retained push constants and actual resources. Older capture analysis found 128-byte AuxData, 5 vec4 VS inputs and set-0 storage buffers; this is specific to observed modules, not a universal UE4 ABI. No claim of shader reconstruction from cooked material metadata.
- **Backend choice:** NRI is a demonstrated candidate, direct Vulkan is a reference path; keep semantic interface independent. Plume/NVRHI remain alternatives, not required parallel implementations. No cross-library performance decision established.

Foundation reports on borrowed bind validation, queue submission, fence ownership, multiview validation, OpenXR leases, wrapped device features and bootstrap prerequisites are preserved on this handoff's base. Additional reports remain at their own refs; do not flatten incompatible code or claim they all shipped.

## Next work (critical path, not another source audit)

1. Resume semantic capture RHI-05 from [R4.1 / 6ebba954](https://github.com/s-ilent/DeracinePCVR/commit/6ebba954a6765605fa15c59ed1b3268d6d61bc1f). Actual complete draw package is the outstanding gate. The prior offline tests are not runtime evidence. Use a color-writing indexed draw with matching geometry and effective shader resources. Keep authorized local runtime execution separate.
2. Run existing standalone Vulkan replay first, with original effective shaders, verified push constants, exact vertex/index/resource bindings, and reference output where available. Refuse unsupported state or label diagnostic substitutions. Distinguish execution from fidelity.
3. Start a dedicated integration branch from the checked original-shader lineage above and adapt the same genuine package to NRI; add only missing capabilities required by the observed draw (e.g. storage buffers, descriptors, push constants), compare results against the direct Vulkan reference. Do not invent an RHI ABI from library names.
4. Extend from one draw to a small ordered pass, with real resource updates and target dependencies; then native OpenXR device/lease smoke test and per-eye output. Actual headset work requires local approval and available SDK/runtime. No native game-frame or performance claim before evidence.
5. Use [Binary Atlas handoff](https://github.com/s-ilent/DeracinePCVR/blob/research/atlas-handoff-20261130/docs/binary-atlas/IMPLEMENTATION_HANDOFF_2026-11-30.md) for specific producer-side blockers. Reopen static questions only when relevant to a runtime failure.

## Branch inventory

56 existing native research branches returned by GitHub search before this handoff (excluding feature/openxr-native-resolution and the new handoff branch). Names are discovery references, not claims of verified contents. Exact implementation tips and ancestry are pinned above; remaining branch heads have not all been independently audited. Preserve every branch until a deliberate integration review.

### Lifetime
- [research/native-command-retention-epochs-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-command-retention-epochs-20261124)
- [research/native-multiqueue-retirement-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-multiqueue-retirement-20261124)
- [research/native-nri-descriptor-lifetime-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-descriptor-lifetime-20261123)
- [research/native-nri-external-image-destruction-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-external-image-destruction-20261123)
- [research/native-nri-lifetime-hardening-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-lifetime-hardening-20261124)
- [research/native-nri-view-wrapper-lifetime-20261125](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-view-wrapper-lifetime-20261125)
- [research/native-timeline-retirement-contract-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-timeline-retirement-contract-20261124)

### Foundation / Vulkan / NRI
- [research/native-nri-barrier-state-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-barrier-state-contract-20261123)
- [research/native-nri-dimension-narrowing-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-dimension-narrowing-20261124)
- [research/native-nri-external-image-ownership-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-external-image-ownership-20261123)
- [research/native-nri-memory-mapping-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-memory-mapping-20261124)
- [research/native-nri-p0-corrections-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-p0-corrections-20261124)
- [research/native-nri-placed-memory-alias-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-placed-memory-alias-20261123)
- [research/native-nri-textured-descriptors-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-textured-descriptors-20261124)
- [research/native-nri-wait-stage-fallback-20261125](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-wait-stage-fallback-20261125)
- [research/native-nri-wrapped-image-barriers-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-wrapped-image-barriers-20261123)
- [research/native-renderer-harness-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-renderer-harness-20261124)
- [research/native-rhi-foundation-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-rhi-foundation-20261123)
- [research/native-rhi-legacy-barriers-20261130](https://github.com/s-ilent/DeracinePCVR/tree/research/native-rhi-legacy-barriers-20261130)
- [research/native-rhi-memory-map-20261128](https://github.com/s-ilent/DeracinePCVR/tree/research/native-rhi-memory-map-20261128)
- [research/native-rhi-memory-mapping-20261126](https://github.com/s-ilent/DeracinePCVR/tree/research/native-rhi-memory-mapping-20261126)
- [research/native-rhi-state-tracker-20261125](https://github.com/s-ilent/DeracinePCVR/tree/research/native-rhi-state-tracker-20261125)
- [research/native-rhi-view-aspects-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-rhi-view-aspects-20261124)
- [research/native-semantic-nri-backend-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-semantic-nri-backend-20261124)
- [research/native-vulkan-timeline-signal-scope-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-vulkan-timeline-signal-scope-20261124)

### Stereo
- [research/native-nri-multiview-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-multiview-contract-20261123)
- [research/native-nri-multiview-layer-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-multiview-layer-contract-20261123)
- [research/native-nri-multiview-layer-count-20261125](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-multiview-layer-count-20261125)
- [research/native-nri-multiview-pipeline-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-multiview-pipeline-contract-20261123)
- [research/native-rhi-multiview-cache-20261129](https://github.com/s-ilent/DeracinePCVR/tree/research/native-rhi-multiview-cache-20261129)

### UE4/shader
- [research/native-nri-original-shader-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-original-shader-20261124)
- [research/native-shader-binder-caller-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-shader-binder-caller-20261124)
- [research/native-shader-creation-provenance-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-shader-creation-provenance-20261123)
- [research/native-shader-resource-correction-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-shader-resource-correction-20261123)
- [research/native-shader-resource-lifecycle-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-shader-resource-lifecycle-20261123)
- [research/native-shader-state-slots-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-shader-state-slots-20261124)
- [research/native-ue418-command-recorder-prototype-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-ue418-command-recorder-prototype-20261124)
- [research/native-ue418-parameter-command-ownership-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-ue418-parameter-command-ownership-20261123)
- [research/native-ue418-shader-provenance-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-ue418-shader-provenance-20261123)

### OpenXR
- [research/native-nri-xr-queue-submit-lock-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nri-xr-queue-submit-lock-20261124)
- [research/native-openxr-format-negotiation-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-openxr-format-negotiation-20261124)
- [research/native-openxr-queue-handoff-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-openxr-queue-handoff-20261124)
- [research/native-openxr-swapchain-ownership-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-openxr-swapchain-ownership-20261123)
- [research/native-openxr-vulkan-bootstrap-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-openxr-vulkan-bootstrap-contract-20261123)
- [research/native-openxr-vulkan-queue-layout-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-openxr-vulkan-queue-layout-contract-20261123)
- [research/native-openxr-vulkan-release-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-openxr-vulkan-release-contract-20261123)
- [research/native-xr-acquire-fifo-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-xr-acquire-fifo-20261124)
- [research/native-xr-image-state-host-tickets-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-xr-image-state-host-tickets-20261124)
- [research/native-xr-queue-arbiter-harness-20261124](https://github.com/s-ilent/DeracinePCVR/tree/research/native-xr-queue-arbiter-harness-20261124)
- [research/native-xr-swapchain-protocol-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-xr-swapchain-protocol-20261123)

### NVRHI
- [research/native-nvrhi-import-ownership-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nvrhi-import-ownership-20261123)
- [research/native-nvrhi-openxr-layout-mapping-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nvrhi-openxr-layout-mapping-20261123)
- [research/native-nvrhi-seeding-order-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nvrhi-seeding-order-20261123)
- [research/native-nvrhi-state-reacquire-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-nvrhi-state-reacquire-20261123)

### Plume
- [research/native-plume-openxr-adoption-contract-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-plume-openxr-adoption-contract-20261123)
- [research/native-plume-openxr-ownership-20261123](https://github.com/s-ilent/DeracinePCVR/tree/research/native-plume-openxr-ownership-20261123)

## Stop policy

Pause hourly library research. No merges, branch deletions, source edits, game launches, asset uploads, SDK installs or benchmarking performed by this consolidation. Resume targeted research only if an implementation experiment demonstrates a concrete unknown.
