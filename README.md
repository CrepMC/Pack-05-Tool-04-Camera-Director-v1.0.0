# Pack 05 — Tool 04: Camera Director

**Version:** 1.0.0
**Upstream:** T03 Creative Director + T02 Product DNA
**Downstream:** T05 Motion Director
**Primary artifact:** `CameraPlan`

Tool 04 chỉ sở hữu camera/canvas: aspect ratio, framing, shot size, camera angle, virtual lens intent, camera path, camera speed, tracking relation, stabilization, crop/safe-zone constraints, start/end framing và continuity.

Tool này không sở hữu subject choreography, environment, lighting, color grade, final generation prompt hay video generation.

Các lỗi pack phải ngăn:
- 9:16 bị rơi về 16:9;
- camera đứng im khi camera plan yêu cầu dolly-back;
- dolly-back bị biến thành digital zoom-out;
- crop chân/quần/giày;
- start far/end near bị đảo;
- orbit/pan ngẫu nhiên;
- wide-angle làm méo sản phẩm;
- camera motion xung đột với Motion Director.

Ba prompt:
1. [`Prompt-01-Foundation-Canvas-Framing-and-Camera-Contract.md`](./prompts/Prompt-01-Foundation-Canvas-Framing-and-Camera-Contract.md)
2. [`Prompt-02-Camera-Grammar-Movement-Lens-and-Constraint-Engine.md`](./prompts/Prompt-02-Camera-Grammar-Movement-Lens-and-Constraint-Engine.md)
3. [`Prompt-03-Production-Hardening-Handoff-Validation-and-Release.md`](./prompts/Prompt-03-Production-Hardening-Handoff-Validation-and-Release.md)
