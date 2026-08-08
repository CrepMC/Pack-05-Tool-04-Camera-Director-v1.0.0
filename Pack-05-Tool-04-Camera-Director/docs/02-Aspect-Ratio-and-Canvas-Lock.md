# Aspect Ratio and Canvas Lock

Explicit 9:16 is hard. Preview, CameraPlan and downstream adapter must agree. Unsupported 9:16 blocks export; never fallback silently to 16:9 and never treat post-cropping a 16:9 render as equivalent.

Errors: CAM_ASPECT_RATIO_MISMATCH, CAM_RUNTIME_RATIO_UNSUPPORTED, CAM_PREVIEW_RATIO_MISMATCH.
