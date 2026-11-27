Data and scripts behind "Giving physical space a memory"

Mirror World (Figures 1 to 12)
  Figures 1 to 11 are made by the scripts in reports/mcr5/figures of the Mirror World repository, from
  the rig's recorded stills and sessions, the viewer's result files and the experiment records of
  25 and 26 November 2026. Every picture of the twin is drawn by the Unity player from recorded camera
  frames (article_inputs.py). One scene and one set of viewpoints are used throughout, and each camera
  keeps one colour in every figure. They run with that repository's environment (Python 3.10).
  article_panels.py        Figures 1, 3, 6, 8, 9 and 10 (images, with marked regions drawn on copies),
                           Figure 4 (orbit3.webm: 120 viewpoints on a circle, three display modes of
                           one frozen frame), Figure 7 (session3.webm: recording objects_20261125a,
                           frames 129 to 597, every third, beside two replays of it), the cover orbit
                           and the project thumbnail. panels.json in media/mw records the scores.
  fig_weights.py           Figure 2: calibrated camera positions over the renderer's overhead view,
                           with the renderer's weight formula evaluated for one point.
  fig_calibration.py       Figure 5's charts, from the joint board solve (experiment 2026-11-25
                           four-cam) and the still drawn with two calibrations.
  fig_measured.py          Figure 11, from the renderer variants, the 60 Hz run and the headset
                           sessions of experiment 2026-11-25 surface-v2.
  Run the three chart scripts with MW_FIG_FONT=Poppins and MW_FIG_OUT=<this article>/media/mw.
  Figure 12 is reports/mcr4/figures/fig_state.py, from experiment E011's saved layout and check.

Omni (Figures 13 to 22)

Recorded phone session (Figures 13 and 14)
  phone_scene.py           Rebuilds one moment of runs/omni-demo-live (23 October 2026) in 3D: each phone's
                           LiDAR depth back-projected with its intrinsics, placed by its calibrated pose,
                           coloured from its own camera and cropped to the work area; rendered from a
                           moving virtual camera. Writes a 120-frame video and scene.json; the page
                           shows those frames as media/scene/fused-orbit.webp (animated WebP).
  phone_segmentation.py    Runs Omni's live single-camera perception (tools/phone_demo.py, detected) with
                           configs/tabletop-phone-learned.json on the same session and draws the accepted
                           masks. Figure 14 is frame 9 of "phone_segmentation.py 48 phone2 --all", 75.7 s
                           into the session; phone_segmentation.json records the run.

Model outputs and dataset frames (Figures 15, 18, 19, 21, 22)
  segmenter_panels.py      Runs the released segmenter (assets/models/omni-segmenter-v1.onnx), the
                           HO-Cap-only model and the embedding model on HO-Cap and OCID frames from the
                           Omni repository's training caches, and writes media/seg/. Frames are drawn at
                           random with fixed seeds (Figure 18 from recordings that passed every gate);
                           images are cropped and overlaid, nothing else.
  panels.json              What segmenter_panels.py chose and measured: recording, camera, frame, crop,
                           matched objects, and the per-frame OCID overlap and boundary measures.
  grids.py                 Writes the image grids into index.html from panels.json.

Data charts (Figures 16, 17, 20), plotted with matplotlib
  plot_charts.py           Plots the three charts from the files below and writes media/charts/*.svg;
                           text is Poppins (fonts/, SIL Open Font License) converted to outlines.
  data/train-run-a-log.jsonl, data/train-run-b-log.json
                           Training logs of the two boundary-target runs (runs/segmenter/dev-a, dev-b).
  data/decoder-sweep-1.json, data/decoder-sweep-2.json
                           The decoder settings sweep on 240 held-out views (runs/segmenter/dev-b).
  data/gates-by-round.csv  Gates passed in validation rounds 6 to 8, with the result file for each row.

All scripts except plot_charts.py and grids.py run with the Omni phone environment from the Omni
repository root (PYTHONPATH=.).
