# NRI legacy multiview render-pass cache — 2026-11-29

Foundation base: `5f8e43294306afa2bb834d1a8066dafb329525ed`; independently observed main: `e2f981c40cba7c8490177c20c179cb3608cc1442`. Isolated research branch; no merge.

## Observations
NRI revision `06ff6f643777e72eda88bc6fb8d56267b85d872f`. Authenticated source retrieval, one-based line numbers:
- [DeviceVK.h:34–39](https://github.com/NVIDIA-RTX/NRI/blob/06ff6f643777e72eda88bc6fb8d56267b85d872f/Source/VK/DeviceVK.h#L34-L39): descriptor equality includes viewMask.
- [DeviceVK.hpp:2741–2747](https://github.com/NVIDIA-RTX/NRI/blob/06ff6f643777e72eda88bc6fb8d56267b85d872f/Source/VK/DeviceVK.hpp#L2741-L2747): cache lookup is a locked linear equality scan, not a hash lookup.
- [2867–2872](https://github.com/NVIDIA-RTX/NRI/blob/06ff6f643777e72eda88bc6fb8d56267b85d872f/Source/VK/DeviceVK.hpp#L2867-L2872): mask enters native subpass; [2918–2920](https://github.com/NVIDIA-RTX/NRI/blob/06ff6f643777e72eda88bc6fb8d56267b85d872f/Source/VK/DeviceVK.hpp#L2918-L2920): nonzero mask also supplies correlation hint.
- [2931–2935](https://github.com/NVIDIA-RTX/NRI/blob/06ff6f643777e72eda88bc6fb8d56267b85d872f/Source/VK/DeviceVK.hpp#L2931-L2935): successful creation stores copied descriptor and handle; copy preserves mask (authenticated source retrieval around line 245).

## Conclusion
Different masks cannot match the same cached descriptor through this path. No missing hash field exists because lookup does not hash. This closes the source-level legacy cache question, not runtime correctness. Correlation is not a guarantee of performance. Host pipeline identity must still distinguish masks. No recovered UE4 interface is claimed.

## Falsifiable next experiment
Instrument vkCreateRenderPass2 with identical valid two-layer attachments and masks 0, 3, 0, 3. Expect two native creations and reuse within each mask, distinct handles across masks. Then render view-index colors and read back layers; repeat dynamic rendering separately. No native execution performed here.

## Retrieval and scope
Public foundation retrieval: Internal Error (), Failed to fetch restricted URL; authenticated self-comparison recovered both heads. Public source find: DisabledError; authenticated file retrieval recovered relevant source. No game assets, executable modifications, shadPS4 backend integration, or performance claims.
