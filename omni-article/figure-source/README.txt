Data and scripts behind "Giving physical space a memory"

Mirror World (Figures 1 to 9)
  The Mirror World figures are made by the scripts in reports/mcr4/figures of the Mirror World
  repository, from the rig's recorded stills, the live viewer's statistics and the dated experiment
  records. They run with that repository's environment (Python 3.10, gsplat 1.5.3).
  web_panels.py            Figure 1's five panels, Figure 5's renderer comparison, Figure 9's views and
                           the cover orbit: still 20261114_013540_recalibration with calibration h,
                           live views from the Unity player and the Air Link session, display exposure
                           raised equally. panels.json in media/mw records the scores and coverage.
  fig_system.py            Figure 2.
  fig_rig.py               Figure 3, timing from experiment E001's 60 s stream test.
  fig_calibration.py       Figure 4, from the rulers, image-registration and scale-cause experiments.
  fig_progress.py          Figure 6, from experiments E006, E024, E025, E033, latency-stages and
                           receiver-uploads.
  fig_live.py              Figure 7, from the viewer statistics of the 48-minute session and the
                           40-minute continuous run.
  fig_state.py             Figure 8, from experiment E011's saved layout and check.
  Run with MW_FIG_FONT=Poppins and MW_FIG_OUT=<this article>/media/mw for the versions shown here.

Omni (Figures 10 to 19)

Recorded phone session (Figures 10 and 11)
  phone_scene.py           Rebuilds one moment of runs/omni-demo-live (23 October 2026) in 3D: each phone's
                           LiDAR depth back-projected with its intrinsics, placed by its calibrated pose,
                           coloured from its own camera and cropped to the work area; rendered from a
                           moving virtual camera. Writes a 120-frame video and scene.json; the page
                           shows those frames as media/scene/fused-orbit.webp (animated WebP).
  phone_segmentation.py    Runs Omni's live single-camera perception (tools/phone_demo.py, detected) with
                           configs/tabletop-phone-learned.json on the same session and draws the accepted
                           masks. Figure 11 is frame 9 of "phone_segmentation.py 48 phone2 --all", 75.7 s
                           into the session; phone_segmentation.json records the run.

Model outputs and dataset frames (Figures 12, 15, 16, 18, 19)
  segmenter_panels.py      Runs the released segmenter (assets/models/omni-segmenter-v1.onnx), the
                           HO-Cap-only model and the embedding model on HO-Cap and OCID frames from the
                           Omni repository's training caches, and writes media/seg/. Frames are drawn at
                           random with fixed seeds (Figure 15 from recordings that passed every gate);
                           images are cropped and overlaid, nothing else.
  panels.json              What segmenter_panels.py chose and measured: recording, camera, frame, crop,
                           matched objects, and the per-frame OCID overlap and boundary measures.
  grids.py                 Writes the image grids into index.html from panels.json.

Data charts (Figures 13, 14, 17), plotted with matplotlib
  plot_charts.py           Plots the three charts from the files below and writes media/charts/*.svg;
                           text is Poppins (fonts/, SIL Open Font License) converted to outlines.
  data/train-run-a-log.jsonl, data/train-run-b-log.json
                           Training logs of the two boundary-target runs (runs/segmenter/dev-a, dev-b).
  data/decoder-sweep-1.json, data/decoder-sweep-2.json
                           The decoder settings sweep on 240 held-out views (runs/segmenter/dev-b).
  data/gates-by-round.csv  Gates passed in validation rounds 6 to 8, with the result file for each row.

All scripts except plot_charts.py and grids.py run with the Omni phone environment from the Omni
repository root (PYTHONPATH=.).
