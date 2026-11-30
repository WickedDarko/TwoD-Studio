# TwoD Studio (`kinema2d`) — Library Asset & Auto-Rig Creation Specification

This specification defines the anatomical part naming rules, canvas dimensions, bone pivot coordinates (`anchorX`, `anchorY`), Z-index layering, Dual-Head (`head` vs. `head_blank` + Facial Sub-Rig) conventions, and custom bone matching rules for **TwoD Studio** across Android and Windows Workstation builds.

---

## 1. Core Coordinate & Orientation Rules

1. **Vertical Bone Rest Convention (`+90°` Downward / `-90°` Upward)**:
   - Spine, neck, and head bones point **upward** (`-90°` world angle in stage coordinates where `-Y` is up).
   - Arms (`upper_arm_l/r`, `lower_arm_l/r`, `hand_l/r`) and legs (`upper_leg_l/r`, `lower_leg_l/r`) hang **downward** (`+90°` world angle) in bind pose.
2. **Sprite World-Fit Formula (`computeSpriteFitForBone`)**:
   - When a sprite is attached to a bone with world bind angle $\theta_{\text{world}}$, `computeSpriteFitForBone()` sets:
     $$\text{sprite.rotation} = -\theta_{\text{world}}$$
   - This keeps vertically drawn artwork upright (`0°` world orientation) at rest while rotating 1:1 with the bone during animation.
   - Bundled art whose long axis must follow a non-upright bind bone (notably wing segments and horizontal creature torso/neck pieces) opts into `alignLongAxisToBone`. The fitting path uses the dominant image axis and the configured anchor side to orient that axis along the bone; `spriteRotation` remains an additional artist-specified twist. Do not enable this for standard upright humanoid limbs or face art.
   - Current bundled uses include articulated parts of Gothic Seraph, Ignis Dragon, Timber Wolf, and Apex T-Rex. Keep the opt-in limited to parts whose painted long axis is intended to follow their bind bone.
3. **CRITICAL — Hand Artwork Orientation (`hand_l.png`, `hand_r.png`)**:
   - Because arms hang downward (`+90°`) and `computeSpriteFitForBone()` keeps the sprite at `0°` world rotation, **all hand sprites MUST be drawn vertically upright with the WRIST at the TOP (`y ≈ 7%..8%`, `anchorY = 0.07..0.08`) and FINGERS pointing DOWNWARD (`y → 100%`)**.
   - **Never** draw hands with fingers pointing toward the top of the PNG canvas, or they will appear upside-down when attached to a downward-hanging forearm.
   - Bundled Apex T-Rex hand attachments use `anchorY = 0.07` to preserve the same wrist-at-top pivot convention.

---

## 2. Dual-Head & Animated Facial Sub-Rig Specification

TwoD Studio supports both **Static Drawn Heads** and **Animated Facial Sub-Rigs** in Character Bundles and `.zip` imports:

| Part Suffix / Filename | Bone ID | `BoneRole` | Default `zIndex` | Pivot `(anchorX, anchorY)` | Purpose |
|---|---|---|---|---|---|
| `*_head.png` | `head` | `BoneRole.head` | `6` | `(0.50, 0.86)` | Complete static head with painted facial features |
| `*_head_blank.png` | `head` | `BoneRole.head` | `6` | `(0.50, 0.86)` | Featureless face base used when Facial Sub-Rig is active |
| `*_hair.png` | `hair` | `BoneRole.hair` | `7` | `(0.50, 0.22)` | Spring-enabled hair layer parented to `head` |
| `*_hat.png` | `hat` | `BoneRole.hat` | `8` | `(0.50, 0.82)` | Hat / crown / helmet accessory parented to `head` |
| `*_eye_l.png` | `eye_l` | `BoneRole.eyeL` | `8` | `(0.50, 0.50)` | Left eye sclera/lashes parented to `head` |
| `*_eye_r.png` | `eye_r` | `BoneRole.eyeR` | `8` | `(0.50, 0.50)` | Right eye sclera/lashes parented to `head` |
| `*_pupil_l.png` | `pupil_l` | `BoneRole.pupilL` | `9` | `(0.50, 0.50)` | Left pupil/iris parented to `eye_l` |
| `*_pupil_r.png` | `pupil_r` | `BoneRole.pupilR` | `9` | `(0.50, 0.50)` | Right pupil/iris parented to `eye_r` |
| `*_brow_l.png` | `brow_l` | `BoneRole.browL` | `10` | `(0.50, 0.50)` | Left eyebrow parented to `head` |
| `*_brow_r.png` | `brow_r` | `BoneRole.browR` | `10` | `(0.50, 0.50)` | Right eyebrow parented to `head` |
| `*_mouth.png` | `mouth` | `BoneRole.mouth` | `9` | `(0.50, 0.50)` | Articulated mouth/lips parented to `head` |

### Interactive Head Mode Prompt (`CharacterLoadHeadMode`)
When a character bundle contains both `head_blank.png` (plus facial sub-rig parts) and `head.png`, TwoD Studio prompts the animator upon stage insertion with three modes:
1. **Full Rig + Animated Facial Sub-Rig**: Attaches `head_blank.png` to `head` and populates the `eye_l/r`, `pupil_l/r`, `brow_l/r`, and `mouth` child bones.
2. **Full Rig + Static Drawn Head**: Attaches `head.png` to `head` and omits the facial sub-rig bones for a lightweight 12-bone hierarchy.
3. **Head & Facial Sub-Rig Only (Close-Up Portrait Rig)**: Creates only `hips -> head` plus the facial sub-rig bones (`eye_l/r`, `pupil_l/r`, `brow_l/r`, `mouth`, `hair`, `hat`) for close-up dialogue shots.

---

## 3. Preset Rig Topologies & Part Naming Specifications

### 3.1 Humanoid Biped (`SkeletonPresetType.humanoid` / `autoRigHumanoid`)
Standard 12-bone biped (+ optional `neck`, `gown`, `cape`, `tail`, `hair`, `hat`, and facial sub-rig):

| Canonical Part Name | Target Bone ID | `BoneRole` | Parent Bone | Default `anchorX, anchorY` | Default `zIndex` |
|---|---|---|---|---|---|
| `torso` / `chest` / `body` | `torso` | `torso` | `hips` | `(0.50, 0.88)` | `0` |
| `gown` / `skirt` / `dress` | `gown` | `gown` | `hips` | `(0.50, 0.08)` | `-1` |
| `cape` / `cloak` | `cape` | `cape` | `torso` | `(0.50, 0.07)` | `-5` |
| `head` / `head_blank` | `head` | `head` | `torso` | `(0.50, 0.86)` | `6` |
| `upper_arm_l` | `upper_arm_l` | `upperArmL` | `torso` | `(0.50, 0.13)` | `-3` |
| `lower_arm_l` | `lower_arm_l` | `lowerArmL` | `upper_arm_l` | `(0.50, 0.12)` | `-2` |
| `hand_l` | `hand_l` | `handL` | `lower_arm_l` | `(0.50, 0.07)` | `-1` |
| `upper_arm_r` | `upper_arm_r` | `upperArmR` | `torso` | `(0.50, 0.13)` | `3` |
| `lower_arm_r` | `lower_arm_r` | `lowerArmR` | `upper_arm_r` | `(0.50, 0.12)` | `4` |
| `hand_r` | `hand_r` | `handR` | `lower_arm_r` | `(0.50, 0.07)` | `5` |
| `upper_leg_l` | `upper_leg_l` | `upperLegL` | `hips` | `(0.50, 0.11)` | `-4` |
| `lower_leg_l` | `lower_leg_l` | `lowerLegL` | `upper_leg_l` | `(0.50, 0.11)` | `-3` |
| `foot_l` | `foot_l` | `footL` | `lower_leg_l` | `(0.32, 0.25)` | `-2` |
| `upper_leg_r` | `upper_leg_r` | `upperLegR` | `hips` | `(0.50, 0.11)` | `1` |
| `lower_leg_r` | `lower_leg_r` | `lowerLegR` | `upper_leg_r` | `(0.50, 0.11)` | `2` |
| `foot_r` | `foot_r` | `footR` | `lower_leg_r` | `(0.32, 0.25)` | `3` |

### 3.2 Winged Biped (`SkeletonPresetType.wingedBiped` / `autoRigWingedBiped`)
Extends the Humanoid Biped with a 6-bone articulated dorsal wing hierarchy (`wing_upper_l/r -> wing_lower_l/r -> wing_feathers_l/r`) parented to `torso`:

| Canonical Part Name | Target Bone ID | `BoneRole` | Parent Bone | Default `anchorX, anchorY` | Default `zIndex` |
|---|---|---|---|---|---|
| `wing_upper_l` | `wing_upper_l` | `wing` | `torso` | `(0.88, 0.28)` | `-8` |
| `wing_lower_l` | `wing_lower_l` | `wing` | `wing_upper_l` | `(0.85, 0.22)` | `-9` |
| `wing_feathers_l` | `wing_feathers_l` | `wing` | `wing_lower_l` | `(0.82, 0.18)` | `-10` |
| `wing_upper_r` | `wing_upper_r` | `wing` | `torso` | `(0.12, 0.28)` | `-6` |
| `wing_lower_r` | `wing_lower_r` | `wing` | `wing_upper_r` | `(0.15, 0.22)` | `-7` |
| `wing_feathers_r` | `wing_feathers_r` | `wing` | `wing_lower_r` | `(0.18, 0.18)` | `-8` |

### 3.3 Quadruped (`SkeletonPresetType.quadruped` / `autoRigQuadruped`)
18-bone quadruped creature rig with front limbs (`upper_arm_l/r -> lower_arm_l/r -> foot_l/r`), hind limbs (`upper_leg_l/r -> lower_leg_l/r -> hind_foot_l/r`), articulated `jaw`, and 2-segment `tail -> tail_tip`:

| Canonical Part Name | Target Bone ID | `BoneRole` | Parent Bone | Default `anchorX, anchorY` |
|---|---|---|---|---|
| `torso` / `body` | `torso` | `torso` | `hips` | `(0.76, 0.50)` |
| `neck` | `neck` | `neck` | `torso` | `(0.65, 0.78)` |
| `head` | `head` | `head` | `neck` | `(0.76, 0.56)` |
| `jaw` | `jaw` | `mouth` | `head` | `(0.80, 0.26)` |
| `ear_l` / `ear_r` | `ear_l` / `ear_r` | `hair` | `head` | `(0.50, 0.86)` |
| `upper_arm_l/r` | `upper_arm_l/r` | `upperArmL/R` | `torso` | `(0.50, 0.12)` |
| `lower_arm_l/r` | `lower_arm_l/r` | `lowerArmL/R` | `upper_arm_l/r` | `(0.50, 0.11)` |
| `foot_l/r` (front paws) | `foot_l/r` | `footL/R` | `lower_arm_l/r` | `(0.58, 0.25)` |
| `upper_leg_l/r` | `upper_leg_l/r` | `upperLegL/R` | `hips` | `(0.50, 0.12)` |
| `lower_leg_l/r` | `lower_leg_l/r` | `lowerLegL/R` | `upper_leg_l/r` | `(0.50, 0.11)` |
| `hind_foot_l/r` | `hind_foot_l/r` | `footL/R` | `lower_leg_l/r` | `(0.58, 0.25)` |
| `tail` / `tail_base` | `tail` | `tail` | `hips` | `(0.14, 0.26)` |
| `tail_tip` | `tail_tip` | `tail` | `tail` | `(0.12, 0.25)` |

### 3.4 T-Rex / Theropod (`SkeletonPresetType.trex` / `autoRigTRex`)
16-bone bipedal apex predator rig with forward-cantilevered torso, massive skull + hinged crushing `jaw`, short clawed forelimbs, digitigrade hind legs, and 3-segment counterbalancing tail (`tail -> tail_mid -> tail_tip`):

| Canonical Part Name | Target Bone ID | `BoneRole` | Parent Bone | Default `anchorX, anchorY` |
|---|---|---|---|---|
| `torso` | `torso` | `torso` | `hips` | `(0.70, 0.55)` |
| `neck` | `neck` | `neck` | `torso` | `(0.68, 0.76)` |
| `head` | `head` | `head` | `neck` | `(0.78, 0.52)` |
| `jaw` | `jaw` | `mouth` | `head` | `(0.78, 0.24)` |
| `upper_arm_l/r` | `upper_arm_l/r` | `upperArmL/R` | `torso` | `(0.50, 0.15)` |
| `lower_arm_l/r` | `lower_arm_l/r` | `lowerArmL/R` | `upper_arm_l/r` | `(0.50, 0.15)` |
| `upper_leg_l/r` | `upper_leg_l/r` | `upperLegL/R` | `hips` | `(0.50, 0.12)` |
| `lower_leg_l/r` | `lower_leg_l/r` | `lowerLegL/R` | `upper_leg_l/r` | `(0.50, 0.12)` |
| `foot_l/r` | `foot_l/r` | `footL/R` | `lower_leg_l/r` | `(0.58, 0.24)` |
| `tail` | `tail` | `tail` | `hips` | `(0.14, 0.30)` |
| `tail_mid` | `tail_mid` | `tail` | `tail` | `(0.14, 0.30)` |
| `tail_tip` | `tail_tip` | `tail` | `tail_mid` | `(0.12, 0.30)` |

### 3.5 Winged Dragon (`SkeletonPresetType.wingedDragon` / `autoRigWingedDragon`)
24-bone mythical dragon rig combining quadruped front/hind limbs, serpentine neck, horned skull + hinged fire-breathing `jaw`, 3-segment sweeping tail (`tail -> tail_mid -> tail_tip`), and dual 3-segment dorsal wings (`wing_upper_l/r -> wing_lower_l/r -> wing_feathers_l/r`).

### 3.6 Tendril / Whip / Chain (`SkeletonPresetType.tendrilChain` / `autoRigTendrilChain`)
N-segment procedural/spring chain (`seg_0 -> seg_1 -> ... -> seg_N`, default 8 segments). Parts named `seg_0` .. `seg_7` (or `segment_0` .. `segment_7`) bind 1:1 to their corresponding segment bone with progressive spring physics.

---

## 4. Custom Bone Naming & Smart Auto-Rigger Matching (`matchPartNameToSkeletonBone`)

When users create custom bones in the Rig Editor or import a `.zip` bundle onto a custom skeleton:
1. **Exact & Suffix Bone ID Match**: A part named `char_wing_upper_l.png` or `pauldron_l.png` is normalized (stripping file extensions and character prefixes) and matched directly against any bone in the target `Skeleton` whose `id` or normalized `name` equals `wing_upper_l` or `pauldron_l`.
2. **Canonical Alias Resolution**: Common anatomical synonyms (`pelvis -> hips`, `chest/body -> torso`, `skirt/dress -> gown`, `cloak -> cape`, `bicep_l -> upper_arm_l`, `forearm_l -> lower_arm_l`, `thigh_l -> upper_leg_l`, `shin_l/calf_l -> lower_leg_l`, `paw_back_l -> hind_foot_l`, `tail_base -> tail`) automatically resolve to the target skeleton's bone IDs.
3. **Role Fallback**: If no exact or alias bone name matches, `inferBoneRoleFromName()` falls back to `BoneRole` matching.
