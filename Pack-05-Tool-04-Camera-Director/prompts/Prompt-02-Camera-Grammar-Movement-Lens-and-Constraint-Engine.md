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

# PROMPT 2/3 — CAMERA GRAMMAR, LENS, MOVEMENT, TRACKING, OPTION ENGINE AND RISK MODEL

Keep Prompt 1 intact. Add the actual Camera Director intelligence.

## 1. Camera option generator

Generate 2–3 valid camera-plan candidates.

Candidates differ in camera execution, not creative concept and not product identity.

Example option families:
- smooth full-body dolly-back commercial;
- stable/near-static premium composition;
- controlled gimbal follow.

Do not make “Luxury Camera”, “Editorial Camera”, “Commercial Camera” if the actual camera parameters are the same.

## 2. Candidate pipeline

1. Build compact camera context from CreativeBrief.
2. Read ProductDNA visibility constraints.
3. Read canvas/ratio lock.
4. Read runtime capability profile.
5. Generate candidate structured objects.
6. Normalize.
7. Validate ratio.
8. Validate product crop.
9. Validate boundary ownership.
10. Score camera fitness.
11. Rank.
12. Present.

## 3. Camera grammar

Every camera candidate includes:
- aspect ratio;
- orientation;
- shot size;
- subject fit;
- angle;
- virtual lens intent;
- start state;
- end state;
- camera movement;
- tracking target;
- camera-subject relationship;
- speed intent;
- zoom policy;
- stabilization;
- continuity;
- product visibility constraints;
- risks.

## 4. Lens intent engine

Bands:
- ultra_wide;
- wide;
- normal;
- short_tele;
- tele.

### Product-fidelity default
Favor natural perspective where product shape and body proportions matter.

### Ultra-wide
Risk:
- exaggerated limbs;
- garment geometry distortion;
- edge stretching;
- fake-looking commercial.

### Tele
Risk:
- spatial compression;
- difficult full-body tracking;
- reduced sense of environment depth.

### Runtime abstraction
If exact focal length is unsupported:
- keep lens_intent;
- keep perspective_goal;
- optional equivalent_mm_hint becomes advisory only.

Never claim guaranteed exact optical behavior.

## 5. Angle engine

Front:
strong product readability.

Eye-level:
neutral faithful geometry.

Slightly low:
can imply confidence but raises distortion risk.

Three-quarter:
use if shape/readability benefit and references support it.

Rear:
only if product/reference needs rear information.

Orbit:
not default.

## 6. Orbit policy

Orbit and large arcs are high-risk for consistency:
- reveal unsupported garment side/back details;
- product changes;
- face/body inconsistency;
- framing drift.

Only suggest orbit if:
- CreativeBrief benefits;
- ProductDNA/reference coverage supports multiple views;
- runtime capability exists;
- consistency risk acceptable.

Otherwise linear movement is preferred.

## 7. Dolly-back engine

Important project pattern:

Camera translates backward in response to changing subject distance so the subject remains readable.

Store:
- mode = dolly_back;
- tracking_target = primary_subject;
- relationship = maintain_stable_subject_scale_relative_to_subject_distance_change;
- speed_intent = smooth_responsive;
- zoom_policy = forbidden where required.

Do NOT state:
“model walks 4 steps”.

## 8. No-zoom engine

Camera translation and digital zoom are different.

When zoom forbidden:
- reject “zoom out”;
- reject “digital pullback”;
- reject “slow zoom”;
- prevent compiler from substituting zoom;
- include guard.

If runtime has no explicit zoom control:
- retain semantic guard;
- mark enforcement confidence lower;
- QA later verifies.

## 9. Camera movement modes

Supported semantic modes:
static,
dolly_back,
dolly_in,
truck,
pan,
tilt,
arc,
partial_orbit,
gimbal_follow,
locked_tracking.

Each candidate should justify movement with a short evidence/intent summary, not hidden reasoning.

## 10. Speed intent

Use semantic:
very_slow,
slow,
moderate,
responsive,
fast_controlled.

Avoid meters/second unless physical scene scale is known.

## 11. Stabilization

Clean commercial:
gimbal_smooth / tripod_like.

Raw social:
controlled_handheld only if CreativeBrief genuinely calls for it.

Avoid accidental shake.

## 12. Subject scale behavior

Allowed:
stable_subject_scale,
gradual_growth,
gradual_reduction,
bounded_variation.

For project start-far/end-near:
gradual_growth may be allowed while full body remains visible.

## 13. Camera phases

Camera phases are camera-only.

Example:
Phase A:
purpose = establish and track full outfit;
framing = full_body;
movement = responsive dolly-back.

Phase B:
purpose = settle final readable frame;
movement = decelerate camera translation;
framing = full_body.

Do not add subject actions or seconds.

## 14. Single-take rule

If continuity single continuous take:
- cuts = false;
- intercuts = false;
- angle jumps = false;
- macro insert = false;
- camera path remains continuous.

Do not “fix” product detail readability by inserting another shot when single take is locked.

## 15. Product-aware camera policies

### Upper garment
Prioritize neckline/torso/pattern readability.

### Pants
Full lower body and feet; reject medium framing that crops pants.

### Dress
Preserve silhouette/hem.

### Footwear
Shoe screen size adequate and no foot crop.

### Bag
Bag remains visible and not edge-cropped.

### Jewelry/watch
May require detail framing. If this conflicts with locked single-take full-body concept, flag the conflict instead of silently changing shot structure.

## 16. 9:16 vertical camera behavior

Portrait canvas changes the safe geometry:
- lateral movement has less horizontal margin;
- large arcs push subject to edges;
- full-body subject may need more camera distance;
- hat increases headroom requirement;
- wide-leg pants require adequate width;
- bag may extend laterally.

Optimize for vertical constraints, not a landscape plan cropped later.

## 17. Camera risk score

Dimensions:
- crop risk;
- aspect-ratio risk;
- perspective distortion;
- product readability;
- scale drift;
- unwanted zoom;
- continuity complexity;
- orbit inconsistency;
- runtime feasibility.

Hard blockers:
- required ratio unsupported;
- critical product crop;
- start/end relation conflict;
- subject choreography leakage.

## 18. Camera option score

Positive dimensions:
product_readability,
creative_fit,
fidelity,
stability,
continuity_simplicity,
runtime_feasibility.

Risk metrics remain separately labeled; high risk is bad.

## 19. Runtime capability adapter

Capability profile should express:
- supported ratios;
- whether ratio is prompt-only or option-level;
- camera movement control availability;
- exact lens hint availability;
- zoom policy control availability;
- stabilization hint availability;
- start/end frame support if any.

Do not hard-code a model name.

## 20. Degrade behavior

If exact camera path unsupported:
- preserve semantic path instructions;
- reduce enforcement confidence;
- never fake that it is guaranteed.

If ratio locked but unsupported:
- block.

If exact lens unsupported:
- degrade to perspective intent.

## 21. Candidate diversity check

Candidates need meaningful camera differences:
- movement;
- stability;
- framing;
- perspective.

Do not generate duplicates.

## 22. Option repair

Repair if:
- ratio wrong;
- crop risk fixable;
- zoom leak;
- orbit unnecessary;
- boundary leak.

Do not repair by mutating product or subject choreography.

## 23. Golden cases

Blue polka-dot collarless V-neck top + beige wide-leg pants:
- 9:16;
- shirt hero;
- full outfit readable;
- no zoom;
- normal perspective;
- dolly-back option;
- stable vertical center.

Pants hero:
- full body;
- feet visible;
- no medium crop.

## 24. Adversarial cases

- model proposes 16:9 because “cinematic”;
- model proposes zoom-out instead of dolly-back;
- model proposes 20mm distortion;
- model proposes orbit despite rear reference missing;
- model adds “model walks 5 steps”;
- candidate adds brick wall;
- candidate adds bokeh/rim light.

Reject or repair.

## 25. Prompt 2 tests

Add:
- camera candidate diversity;
- 9:16 candidate consistency;
- unsupported ratio;
- dolly/no-zoom;
- pants no-crop;
- wide lens warning;
- orbit risk;
- single-take continuity;
- vertical lateral-edge risk;
- subject choreography leakage.

## 26. Completion

Report:
- camera option generator;
- lens engine;
- movement engine;
- runtime capability handling;
- risk/scoring;
- tests.

STOP before production handoff hardening.

# EXTENDED IMPLEMENTATION APPENDIX — PROMPT 2

## A. Camera-context builder

Build a compact structured context before model generation:
- creative objective;
- product hero;
- product visibility priorities;
- aspect ratio;
- continuity mode;
- abstract pacing;
- runtime camera capability;
- strict guards.

Do not feed entire chat history.

## B. Candidate generation strategy

Ask the model/runtime for structured camera candidates only.

The candidate generator should not decide validity. Validation remains separate.

This prevents a single model call from both inventing and approving its own unsafe plan.

## C. Camera candidate normalization

Normalize:
- aliases;
- movement vocabulary;
- lens vocabulary;
- angle vocabulary;
- stabilization vocabulary.

Example:
“pull back” may map to dolly_back only if text indicates camera translation, not zoom.

Ambiguous “pull back” should be reviewed/normalized carefully.

## D. Dolly-back semantics

Define an invariant:
camera_position changes backward relative to subject-facing axis.

Do not equate:
- smaller subject scale;
- zoom-out;
- wider lens.

A dolly-back can maintain scale or allow modest scale change depending relation.

## E. Tracking modes

`subject_locked_center`
keeps subject near a central zone.

`subject_guided`
allows controlled composition movement.

`position_locked`
camera static.

Choose based on CreativeBrief, but vertical ads generally need strong edge control.

## F. Vertical lateral tolerance

For 9:16, horizontal safe margin is relatively scarce.

Arc/truck movement should estimate lateral displacement risk.

If bag or wide garment extends laterally, reduce arc/truck intensity.

## G. Angle transitions

In single take, switching front to three-quarter is only valid if achieved by continuous camera path.

Do not list:
Shot 1 front.
Shot 2 side.
unless multi-shot is allowed.

## H. Lens and distance coupling

Lens intent and camera distance interact.

Do not choose a short-tele full-body plan requiring impossible distance without warning.

Do not use ultra-wide simply to fit full body in a small scene if product fidelity is critical; flag environment/spatial feasibility for downstream coordination.

## I. Perspective distortion guards

Add guard language:
- maintain realistic human proportions;
- preserve garment geometry;
- avoid exaggerated limb length;
- avoid edge stretching.

This is product fidelity, not body-ideal optimization.

## J. Camera height

Optional semantic camera-height:
eye_level,
chest_level,
waist_level,
low.

Do not bind to exact centimeters unless scene scale exists.

For pants:
slightly lower can emphasize garment, but high distortion risk must be considered.

## K. Horizon policy

Commercial stability:
stable horizon.

Controlled handheld can allow tiny variation.

Random rolling horizon is a quality risk.

## L. Pan and tilt use

Pan/tilt can re-center or reveal but should not compensate for a fundamentally wrong framing plan.

If full body is required, choose adequate distance/framing first.

## M. Arc/orbit constraints

Partial arc may be allowed only with:
- product multi-view confidence;
- safe vertical geometry;
- continuity;
- low occlusion risk.

Full orbit should normally be high-risk for this pipeline.

## N. Static-camera option

Static is not always wrong.

If CreativeBrief is catalog/premium and subject motion later provides enough visual interest, static camera can be a valid low-risk option.

But do not silently choose static when upstream explicitly requires camera tracking behavior.

## O. Stabilization and motion feel

`gimbal_smooth`:
polished commercial.

`tripod_like`:
very stable.

`natural_micro_motion`:
slightly organic.

`controlled_handheld`:
higher energy/risk.

The stabilization choice does not define subject motion.

## P. Camera acceleration

Optional semantic:
soft_start;
constant;
soft_stop.

For final settle:
camera deceleration can be planned without saying subject stops.

## Q. Final camera settle

End state can require:
- minimal camera drift;
- stable horizon;
- stable subject zone.

Motion Director separately determines body final state.

## R. Subject-scale tolerance

If stable scale target:
define semantic tolerance:
tight,
moderate,
loose.

Do not pretend exact percentage compliance if runtime cannot measure/control it.

## S. Product readability conflict solver

If full-body makes shirt details too small:
rank options:
1. preserve hard crop rule;
2. choose natural closer full-body if possible;
3. choose slightly different lens/distance;
4. flag tradeoff.

Never break hard crop lock.

## T. Runtime feasibility score

Capability-aware:
SUPPORTED direct controls score higher.
SEMANTIC_ONLY adds uncertainty.
UNSUPPORTED hard requirement blocks.

## U. Camera-plan compactness

Canonical CameraPlan should not contain pages of prose.

Supporting explanation can live in UI/debug docs.

Structured fields must remain concise for downstream handoff.

## V. Anti-camera-hallucination

Do not invent:
- cranes;
- drones;
- impossible rigs;
- multi-camera switches;
unless project explicitly supports them.

Prefer feasible semantic plans.

## W. Prompt 2 definition of done

A user can compare 2–3 camera options and understand:
- ratio;
- framing;
- lens/perspective;
- movement;
- start/end;
- risk;
without reading a raw generation prompt.
