# NRI legacy Vulkan barrier conversion — 2026-11-30

Foundation base: 5f8e43294306afa2bb834d1a8066dafb329525ed; main: e2f981c40cba7c8490177c20c179cb3608cc1442. Isolated research branch; no merge.

## Evidence
NRI commit 06ff6f643777e72eda88bc6fb8d56267b85d872f, blob 83ca6f7829a712e768a835ae0d02eba2697d6921, [CommandBufferVK.hpp:2717–2777](https://github.com/NVIDIA-RTX/NRI/blob/06ff6f643777e72eda88bc6fb8d56267b85d872f/Source/VK/CommandBufferVK.hpp#L2717-L2777). Authenticated source retrieval.

The fallback converts each image barrier to a legacy Vulkan barrier while retaining image, layout pair, queue-family indices and complete subresource range. Buffer offsets and sizes are likewise copied from the already constructed barriers. Stage masks are converted and unioned across all barriers in the call; empty aggregate source/destination scopes become top/bottom of pipe respectively. Region-local dependency flag survives. Thus range preservation is established for both paths at source level, but stage-scope equivalence is not established: conversion helpers and aggregate scopes require separate validation.

## Design implication
Keep texture state per aspect/mip/layer even on legacy Vulkan. Prefer synchronization2 where enabled; do not infer equivalent stage precision from identical ranges. Direct Vulkan could partition legacy barrier batches by stage pair; NRI callers could issue separate barrier calls if necessary. No performance claim.

## Falsifiable experiment
Capture dispatch for two image barriers with distinct layer ranges and stage pairs, once per synchronization mode. Assert exact ranges, layouts and queue indices; assert legacy stage masks equal union of converted masks. Then test empty scopes and access/stage conversion helpers. No native execution performed. No game assets, executable changes or emulator integration.

## Retrieval blockers
Public foundation URL: Failed to fetch restricted URL; authenticated comparison succeeded. Public source line retrieval: DisabledError; authenticated file retrieval succeeded.
