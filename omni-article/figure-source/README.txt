Data and scripts behind "Giving physical space a memory"

Mirror World (Figures 1 to 8)
  Figures 1 to 7 are made by the scripts in reports/mcr5/figures of the Mirror World repository, from
  the rig's recorded stills and sessions, the viewer's result files and the experiment records of
  25 and 26 November 2026. Every picture of the twin is drawn by the Unity player from recorded camera
  frames (make_inputs.py). They run with that repository's environment (Python 3.10).
  web_panels.py            Figure 1's five panels, Figure 4's stages, Figure 5's recorded session,
                           Figure 6's renderer comparison and the cover orbit: still
                           rig4_20261125_objects_normal and recording objects_20261125a with calibration
                           rig4_bundle_20261125a, display gain raised equally. panels.json in media/mw
                           records the scores.
  fig_system.py            Figure 2.
  fig_calibration.py       Figure 3, from the joint board solve (experiment 2026-11-25 four-cam) and the
                           still drawn with two calibrations.
  fig_measured.py          Figure 7, from the renderer variants, the 60 Hz run and the headset sessions
                           of experiment 2026-11-25 surface-v2.
  Run with MW_FIG_FONT=Poppins and MW_FIG_OUT=<this article>/media/mw for the versions shown here.
  Figure 8 is reports/mcr4/figures/fig_state.py, from experiment E011's saved layout and check.

Omni (Figures 9 to 18)

Recorded phone session (Figures 9 and 10)
  phone_scene.py           Rebuilds one moment of runs/omni-demo-live (23 October 2026) in 3D: each phone's
                           LiDAR depth back-projected with its intrinsics, placed by its calibrated pose,
                           coloured from its own camera and cropped to the work area; rendered from a
                           moving virtual camera. Writes a 120-frame video and scene.json; the page
                           shows those frames as media/scene/fused-orbit.webp (animated WebP).
  phone_segmentation.py    Runs Omni's live single-camera perception (tools/phone_demo.py, detected) with
                           configs/tabletop-phone-learned.json on the same session and draws the accepted
                           masks. Figure 10 is frame 9 of "phone_segmentation.py 48 phone2 --all", 75.7 s
                           into the session; phone_segmentation.json records the run.

Model outputs and dataset frames (Figures 11, 14, 15, 17, 18)
  segmenter_panels.py      Runs the released segmenter (assets/models/omni-segmenter-v1.onnx), the
                           HO-Cap-only model and the embedding model on HO-Cap and OCID frames from the
                           Omni repository's training caches, and writes media/seg/. Frames are drawn at
                           random with fixed seeds (Figure 14 from recordings that passed every gate);
                           images are cropped and overlaid, nothing else.
  panels.json              What segmenter_panels.py chose and measured: recording, camera, frame, crop,
                           matched objects, and the per-frame OCID overlap and boundary measures.
  grids.py                 Writes the image grids into index.html from panels.json.

Data charts (Figures 12, 13, 16), plotted with matplotlib
  plot_charts.py           Plots the three charts from the files below and writes media/charts/*.svg;
                           text is Poppins (fonts/, SIL Open Font License) converted to outlines.
  data/train-run-a-log.jsonl, data/train-run-b-log.json
                           Training logs of the two boundary-target runs (runs/segmenter/dev-a, dev-b).
  data/decoder-sweep-1.json, data/decoder-sweep-2.json
                           The decoder settings sweep on 240 held-out views (runs/segmenter/dev-b).
  data/gates-by-round.csv  Gates passed in validation rounds 6 to 8, with the result file for each row.

All scripts except plot_charts.py and grids.py run with the Omni phone environment from the Omni
repository root (PYTHONPATH=.).
