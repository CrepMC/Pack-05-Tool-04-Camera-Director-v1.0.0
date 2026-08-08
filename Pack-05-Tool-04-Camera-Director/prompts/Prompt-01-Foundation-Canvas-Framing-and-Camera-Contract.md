# ROLE AND SYSTEM BOUNDARY

You are building **Tool 04 — Camera Director** for a multi-tool Google Flow AI video production system.

Upstream:
- T02 Product DNA defines what the product is and what must never change.
- T03 Creative Director defines creative/commercial intent.

This tool:
- owns camera/canvas decisions only.

Downstream:
- T05 Motion Director designs subject/body motion around this CameraPlan.
- T06 Environment Director designs scene/background.
- T07 Cinematic Director designs lighting, depth-of-field intent, grading and optical mood.
- T08 QA Vision verifies the resulting video.
- T09 Prompt Optimizer repairs generation instructions.

ProductDNA and ConsistencyLockSpec are immutable.

# ABSOLUTE GOALS

The Camera Director must make the product readable, faithful, stable and technically compatible with the requested output canvas.

It must explicitly prevent:
- requested vertical output silently becoming 16:9;
- feet/legs/product-critical areas being cropped;
- camera translation being replaced by digital zoom;
- start and end framing being reversed;
- random orbit or lateral drift;
- extreme perspective distortion;
- subject-motion choreography leaking into camera logic;
- camera settings being buried in an unstructured prose prompt.

# ABSOLUTE NON-GOALS

Do not:
- generate or edit images;
- generate video;
- choreograph model walking, hands, turns, poses or stop states;
- design environment/background;
- design lighting/color grade/DOF;
- mutate ProductDNA;
- assemble the final video-generation prompt;
- fake runtime support for a capability that is unavailable.

# PROMPT 1/3 — FOUNDATION, CANVAS, FRAMING, STATE MACHINE AND UI

Implement the foundation of Tool 04. Preserve existing repository conventions and every completed upstream feature.

## 1. Architecture

Create or equivalent modular responsibilities for:
- `domain/cameraPlan`
- `domain/canvas`
- `domain/framing`
- `domain/cameraState`
- `domain/visibilityConstraints`
- `domain/cameraRisk`
- `domain/errors`
- `adapters/creativeBriefAdapter`
- `adapters/cameraCapabilityAdapter`
- `services/inputValidator`
- `services/canvasService`
- `services/framingService`
- `services/visibilityService`
- `services/boundaryValidator`
- `services/exportService`
- `state/cameraDirectorStateMachine`
- UI components for upstream summary, ratio, framing, lens, movement, start/end states, continuity, risks, preview and export.

Do not put all logic into App.tsx.

## 2. Input contract

The tool receives:
- a valid CreativeBrief;
- ProductDNA reference/payload;
- ConsistencyLockSpec;
- optional project-level output constraints.

Validate:
- source schema/version;
- status;
- source hashes where available;
- primary product;
- product hierarchy;
- critical visibility attributes;
- campaign/platform intent;
- stale source state.

If invalid, disable camera planning and show a precise error.

## 3. Canvas is a hard domain object

Create:
- aspect_ratio;
- orientation;
- ratio_lock;
- source_of_ratio;
- safe_zone_policy;
- optional overlay-safe margins.

Supported planned ratios:
9:16
4:5
1:1
16:9
21:9 optional.

### Critical historical guard
The project has previously produced 16:9 even when vertical output was expected. Fix this structurally.

If 9:16 is explicit:
- CameraPlan says 9:16;
- orientation says portrait;
- preview is portrait;
- adapter mapping must preserve 9:16;
- export is blocked if runtime cannot support it;
- no silent default/fallback to 16:9;
- no “generate 16:9 then crop later” as equivalent behavior.

## 4. Ratio precedence

Use precedence:
1. explicit user hard requirement;
2. explicit project hard requirement;
3. campaign/platform requirement;
4. user camera choice;
5. project default;
6. runtime default only if nothing else exists.

Runtime default never overrides a hard requirement.

## 5. Framing model

Structured fields:
- primary_shot_size;
- subject_fit;
- headroom_policy;
- footroom_policy;
- screen_zone;
- optional subject-scale range;
- critical product regions.

Allowed fit policies:
- full_body_required;
- mostly_full_body;
- upper_body_priority;
- product_detail_priority;
- balanced.

## 6. Product-aware visibility compiler

Compile ProductDNA into camera constraints.

Examples:

Upper garment main product:
- neckline visible;
- torso visible;
- sleeve silhouette visible if identity-critical;
- major pattern/logo readable.

Pants:
- waist through shoes visible;
- both legs readable;
- no crop at knees/ankles.

Footwear:
- shoes inside frame with footroom.

Dress:
- hem and silhouette if identity-critical.

Bag:
- bag must not be hidden by frame edge.

Confirmed accessories:
- remain frame-compatible when CreativeBrief requires outfit continuity.

Output:
`must_be_visible[]`
`crop_forbidden[]`
`screen_readability_priorities[]`

## 7. Absence of camera crop is not cosmetic

If ProductDNA requires pants full form or footwear, crop is a hard validation error, not a warning.

Error examples:
- CAM_CRITICAL_CROP
- CAM_PRODUCT_REGION_OUTSIDE_SAFE_ZONE
- CAM_FOOTROOM_VIOLATION.

## 8. Start camera state

Explicitly model:
- shot_size;
- subject_scale_intent;
- view_angle;
- camera_distance_intent;
- composition notes.

Support project behavior where the start state is farther away, not close.

Do not infer from the word “start frame” alone.

## 9. End camera state

Explicitly model:
- shot_size;
- subject_scale_intent;
- view angle;
- distance intent;
- stable final composition requirement.

The end may be closer/larger while still respecting no-crop constraints.

Motion Director later decides whether subject physically stops; Camera Director only defines the final camera composition.

## 10. Start/end relation validator

Provide internal relation:
- far_to_near;
- near_to_far;
- stable_distance;
- custom.

Detect accidental reversal:
`CAM_START_END_RELATION_REVERSED`.

## 11. Preview diagram

Create a non-generative camera preview:
- ratio frame;
- safe zones;
- subject rectangle;
- headroom/footroom;
- product critical regions;
- start vs end subject-scale ghosts/overlays if useful.

This is a UI diagram, not an image-generation action.

## 12. Canvas consistency validator

Compare:
- UI selected ratio;
- CameraPlan ratio;
- preview ratio;
- runtime adapter output mapping.

Any disagreement blocks approval/export.

## 13. State machine

Implement:
WAITING_INPUT
VALIDATING_INPUT
INPUT_REJECTED
READY_FOR_CAMERA
BUILDING_CAMERA_OPTIONS
OPTIONS_READY
USER_SELECTION
EDITING_PLAN
VALIDATING_VISIBILITY
VALIDATING_BOUNDARIES
READY_FOR_APPROVAL
LOCKED
EXPORTING
EXPORTED
BLOCKED

No export from DRAFT.
No approval with critical crop or ratio mismatch.

## 14. Boundary validator

Camera Director may discuss camera.

It must reject body choreography such as:
- model walks four steps;
- turn 45 degrees;
- put hand on waist;
- stop for two seconds.

It must reject environment ownership:
- brick wall;
- marble lobby;
- street props.

It must reject cinematic ownership:
- warm rim light;
- film grain;
- shallow DOF;
- LUT/color grade.

If imported text contains these, store as untrusted downstream preference notes only if architecture supports it; do not execute here.

## 15. UI

Panels:
1. Creative Summary
2. Product Visibility Locks
3. Canvas & Aspect Ratio
4. Framing
5. Start State
6. End State
7. Lens/Perspective shell
8. Movement shell
9. Continuity
10. Camera Risks
11. Preview Diagram
12. Approve & Export

Ratio selector must show:
- selected ratio;
- source;
- hard/soft lock;
- runtime support status.

Example:
`9:16 — Locked by Project — Supported`.

## 16. User edit semantics

Editing CameraPlan never edits CreativeBrief or ProductDNA.

Locked CameraPlan edits create a revision request/new version.

## 17. Error catalog

At minimum:
CAM_INPUT_SCHEMA_INVALID
CAM_INPUT_STALE
CAM_PRIMARY_PRODUCT_MISSING
CAM_ASPECT_RATIO_MISMATCH
CAM_RUNTIME_RATIO_UNSUPPORTED
CAM_ORIENTATION_MISMATCH
CAM_PREVIEW_RATIO_MISMATCH
CAM_CRITICAL_CROP
CAM_PRODUCT_REGION_OUTSIDE_SAFE_ZONE
CAM_SUBJECT_TOO_SMALL
CAM_START_END_RELATION_REVERSED
CAM_SUBJECT_CHOREOGRAPHY_LEAK
CAM_ENVIRONMENT_LEAK
CAM_CINEMATIC_LEAK
CAM_OUTPUT_SCHEMA_INVALID
CAM_HANDOFF_FAILED.

Every error has:
code,
severity,
field/path,
message,
blocking,
recommended action.

## 18. Accessibility

- ratio control keyboard accessible;
- no status by color alone;
- preview has textual equivalent;
- errors focusable;
- mobile panels usable;
- bottom approval control respects safe area.

## 19. Performance

- no model call when changing tabs;
- no binary images serialized into artifact;
- memoize derived visibility constraints;
- preview diagram is lightweight.

## 20. Prompt 1 tests

Create tests for:
1. valid upstream;
2. invalid upstream;
3. stale CreativeBrief;
4. 9:16 selected;
5. 9:16 preview;
6. ratio mismatch;
7. unsupported ratio;
8. pants crop violation;
9. neckline crop violation;
10. start far/end near relation;
11. accidental reversal;
12. body choreography leak;
13. environment leak;
14. cinematic leak;
15. export disabled before lock.

## 21. Prompt 1 completion

After implementation:
- run build;
- run typecheck/tests;
- fix compile/runtime errors;
- summarize files;
- report capability adapter assumptions honestly.

STOP. Do not implement full camera option generation yet.

# EXTENDED IMPLEMENTATION APPENDIX — PROMPT 1

## A. Data ownership matrix

Create an explicit ownership table in code/docs:

CameraPlan owns:
- aspect ratio;
- orientation;
- framing;
- camera state;
- lens perspective;
- camera movement;
- camera continuity;
- camera visibility guards.

CreativeBrief owns:
- concept;
- brand tone;
- commercial objective;
- product emphasis intent;
- abstract pacing intent.

MotionPlan will own:
- steps;
- body path;
- hand path;
- turn;
- pose;
- stop state;
- timing.

EnvironmentPlan will own:
- background;
- props;
- scene geometry.

CinematicPlan will own:
- lighting;
- depth-of-field look;
- color;
- exposure/mood.

Use this ownership table inside validators so later developers cannot casually merge responsibilities.

## B. CameraPlan internal types

Prefer typed subobjects:
`CanvasSpec`
`FramingSpec`
`LensSpec`
`CameraMovementSpec`
`CameraState`
`ContinuitySpec`
`VisibilityConstraintSpec`
`CameraGuard`
`CameraRisk`

Avoid a generic `settings: Record<string, any>`.

## C. Ratio source provenance

Store the origin of ratio:
- USER_HARD;
- PROJECT_HARD;
- CAMPAIGN_DEFAULT;
- CAMERA_RECOMMENDATION;
- RUNTIME_DEFAULT.

When ratio is USER_HARD or PROJECT_HARD, ratio_lock must be true.

This makes it impossible for downstream code to treat all ratios as equal suggestions.

## D. Ratio adapter test seam

The camera capability adapter must have one testable function similar in responsibility to:
`mapCanvasToRuntime(CameraPlan.canvas, capabilityProfile)`.

Unit test:
input 9:16 hard lock.
expected output exactly the runtime representation for 9:16.

Do not scatter aspect ratio mapping across UI, prompt compiler and generation call.

## E. Runtime support states

For each capability use:
SUPPORTED
SEMANTIC_ONLY
UNSUPPORTED
UNKNOWN

Example:
aspect ratio 9:16 → SUPPORTED.
exact 50mm lens → SEMANTIC_ONLY.
physical camera coordinates → UNSUPPORTED.

UI should distinguish “semantic-only” from real direct control.

## F. Canvas preview mathematics

Use normalized 0..1 canvas coordinates.

The preview must not require pixel resolution.

Subject box:
x, y, width, height.

Safe zone:
top, bottom, left, right margins.

Product regions:
normalized rectangles or semantic markers.

This enables ratio-independent validation and makes 9:16 vs 16:9 obvious.

## G. Product-region geometry

For upper garment:
neckline region may be a semantic rectangle inside subject box.

For pants:
lower-body region from waist through feet.

For shoes:
foot boxes.

The geometry is approximate UI/validation metadata, not a claim of perfect computer vision.

## H. Full-body rule

When `full_body_required`:
- subject box top must stay below top safe margin;
- subject box bottom must stay above bottom safe margin;
- both foot anchors must be visible if represented;
- no plan option may choose medium/medium-close framing.

If the subject becomes too small, show readability warning rather than secretly violating full-body.

## I. Main-product priority

Camera Director may choose a product-readable screen position but must not change product role.

If CreativeBrief hero is shirt:
CameraPlan can keep shirt near central attention zone.

If primary is pants:
the camera must not frame upper-body-only even if it looks fashionable.

## J. Companion product consistency

Companion items remain compatible with framing.

Example:
shirt hero + pants companion:
a medium shot might show shirt well but destroy outfit continuity.
If CreativeBrief says full outfit matters, reject that framing.

## K. Accessory geometry

Confirmed hat:
increase required headroom.

Confirmed bag:
consider lateral safe zone.

Large accessory must not be used as justification to crop the main product; surface a tradeoff.

## L. Start/end editor

UI should allow paired comparison:

START
- farther
- full body
- front

END
- nearer
- full body
- front
- stable settle

Show arrow `far → near`.

If user reverses, warn immediately when project rule is fixed.

## M. Camera-state invariants

Examples:
- ratio same start/end within single shot;
- orientation same;
- product identity same;
- continuity mode single;
- start/end angle jumps forbidden unless a continuous camera transition is explicitly possible.

## N. Preview does not imply rendering

Label preview:
“Composition Diagram”.
Never call it “Generated Preview” unless actual generation exists in a different tool.

## O. UI safe defaults

For short-form fashion:
9:16;
portrait;
full-body when outfit/pants requires;
normal perspective placeholder;
zoom forbidden;
single continuous take if upstream says continuous.

Defaults must remain editable only where not hard locked.

## P. Error severity policy

Critical:
ratio mismatch, unsupported hard ratio, critical crop.

Error:
start/end reversal, invalid source.

Warning:
wide-lens distortion risk, scale readability tradeoff.

Info:
semantic-only lens capability.

## Q. No silent correction

Do not auto-change user hard 9:16 to 4:5.
Do not auto-change full-body to medium.
Do not auto-remove a product visibility lock.
Ask or block.

## R. App integration

If repository already has shared state/router:
integrate using existing patterns.

Do not duplicate a second app shell or replace upstream code.

## S. Prompt 1 definition of done

The foundation is only complete if a maintainer can load a valid fixture and visually verify:
- correct source identity;
- correct 9:16 frame;
- correct product-safe regions;
- correct start/end states;
- correct lock state;
without any AI generation call.
