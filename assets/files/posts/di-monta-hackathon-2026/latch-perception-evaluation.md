# Saved-image perception update

Recommended model: `output/latch-perception-update-v2/shared-latch-model.npz`.
It loads through the existing `LatchPerception.load()` in both dataset tools
and autonomous simulation. It keeps the original score **0.55**, ambiguity
margin **0.04**, and search scales **0.85, 1, 1.15**. No robot motion, renderer
or hardware connection was used for this update.

The model has three appearance examples:

1. Original real frame 22 from recording `1796819615843304360`.
2. One saved closed-latch Isaac image from the revised geometry, stage 005 of
   `output/latch-realshape/latch-stages-20261214T050025_879157Z`. Static CAD and
   the saved image-owned camera pose annotate this training crop/contact point.
   Runtime inference does not access CAD pose or simulated latch state.
3. An assistant-reviewed crop of frame 20 from the **same original real
   recording**, covering a different camera tilt. Its approximate pixel contact
   is not a measured physical fingertip calibration. The annotation is stored
   in `calibration/latch/real-training-examples.json`, separate from user labels.

## Use of the processed dataset

`../team-blue/data/Pre_Processed_Data/` contains multiple exports of the same
recordings. Highest revision/latest export is selected per recording
fingerprint. Three distinct latch recordings contain **573 reviewed frames**:
14 labelled visible, 12 partial, 74 absent, 172 occluded and 301 unknown.
Unscrewing exports are excluded from latch training/evaluation.

These exports have visibility and task events, but no latch boxes, image contact
points or selected templates. All original exports are marked train. This
evaluation explicitly reserves the two non-seed **recordings** for testing;
duplicate exports never become independent test data. All 26 visible/partial
and all 74 absent frames are evaluated. Unknown labels are not treated as
negatives. Touch/push/release events remain useful for motion references but
cannot supply a visible latch crop or exact camera calibration by themselves.

## Results

On the two held-out real recordings:

| Check | Original model | Updated model |
|---|---:|---:|
| Accepted on 9 labelled fully visible frames | 5 | 6 |
| Accepted on 6 partial frames | 0 | 0 |
| False accepts on 61 labelled absent frames | 0 | 0 |

The accepted held-out boxes were visually reviewed and cover the latch. This
is not a pixel-error benchmark: the user labels do not contain independent
boxes/contact positions. Three labelled visible views remain undetected. The
method still lacks enough appearance coverage to claim real-robot robustness.

A separate deterministic sample of **18 labelled occluded images** (six per
recording, spread over the episode) produced zero accepted proposals with
either model. This does not test all occlusions or establish an occlusion
classifier. Partial and occluded rejection is not proof of correct visibility
estimation.

The additional saved Isaac capture at stage 007 changes from rejected **0.289**
to accepted **0.875**, with its box over the latch. The metric stage succeeds
and estimates a closed-latch angle near **1.58 degrees**, within the existing
initial-angle gate. This is a separate RGB/noise capture at the **same camera
pose**, not new-view generalization or measured physical contact accuracy.
Stages 006 and 008 are exact image copies of 005 and 007 respectively; they
are not independent validation images. No full push was tested.

Evaluation, per-frame predictions and provenance are under
`output/latch-perception-update-v2/`. `heldout-accepted-audit.png` shows the six
accepted boxes; `sim-stage-007-updated.png` shows the saved simulation result.
The original real model, source recordings and user annotation files are
unchanged.

## Reproduce from saved inputs

From `door-opening-backup`:

```bash
.venv-physics/bin/python -m door_opening_backup.perception_rehearsal \
  --processed-root ../team-blue/data/Pre_Processed_Data \
  --sim-stages output/latch-realshape/latch-stages-20261214T050025_879157Z \
  --seed-model output/latch-review/perception-scan/seed-latch-model.npz \
  --real-examples calibration/latch/real-training-examples.json \
  --output output/latch-perception-update-v2
```

This command requires those specific saved revised-geometry images. Do not
substitute an older geometry run. The report hashes the geometry, seed model,
training images and result for traceability. The separate occlusion sampling
script is saved as `output/latch-perception-update-v2/check-occlusions.py`.

For the next interactive simulation, replace only the model argument with:

```bash
--model output/latch-perception-update-v2/shared-latch-model.npz
```

Keep the `output/latch-realshape` simulation calibration/motion/sensor/alignment
profiles. Real dataset evaluation can load the same appearance model with a
separate measured real calibration. Hand-eye/finger offsets and real latch
geometry are not inferred by adding appearance templates.
