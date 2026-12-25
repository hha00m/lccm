# LCCM: luminance-conditioned chrominance modeling

Code, image identifiers and detector scores behind the manuscript. Runs on a CPU (about 6 hours on 2 cores).

Python 3.12+ with: numpy scipy pandas scikit-learn scikit-image opencv-python onnxruntime torch torchvision timm matplotlib pillow

## Downloads (place in cache/dl)
| File | Source |
|---|---|
| voc_tv.zip, voc_te.zip | github.com/ultralytics/assets, release v0.0.0: VOCtrainval_06-Nov-2007.zip, VOCtest_06-Nov-2007.zip |
| flickr.zip | github.com/jbrownlee/Datasets, release Flickr8k: Flickr8k_Dataset.zip |
| ddcolor.onnx, ddcolor_artistic.onnx, deoldify_artistic.onnx, deoldify_stable.onnx, deoldify.onnx | github.com/facefusion/facefusion-assets, release models-3.0.0 |
| neucol_G.pth, neucol_model.py | github.com/zeruniverse/neural-colorization: release 1.1 G.pth, and model.py |
| clip_b32.pt | github.com/mlfoundations/open_clip, v0.2-weights: vit_b_32-quickgelu-laion400m_e32-46683a32.pt |
| resnet18.pth, mnv3.pth | github.com/rwightman/pytorch-image-models: resnet18_a1_0-d63eafa0.pth (v0.1-rsb-weights), mobilenetv3_large_100_ra-f55367f5.pth (v0.1-weights) |

## Order (from code/, with PYTHONPATH=.)
1. `01_prepare_data.py`
2. `02_colorize.py X` for X in ddcolor, ddcolor_art, deoldify_art, deoldify_sta (and deoldify_vid, neucol for the blind test)
3. `03_diffusion_colorizer.py feats`, then `train 70`, then `sample`
4. `04_density.py 14`
5. `05_features.py C` for C in native bm64 bm128 jpeg90 jpeg75 jpeg50 resize noise; then `05b`, `05c`, `05d`, `05e`
6. `06_cnn.py V C S` for V in rgb corr ns, C in native bm64, S in 0 1 2
7. `07_evaluate.py`, `07b_blind_test.py`, `08_analyze.py`

Tables 2-5: results/results.json. Table 6: results/blind.json. Per-image scores: scores.npz and cnn_*.npz.
`09_figures.py` also needs analysis.json (included) in cache/out.
Step 3 trains for a fixed wall-clock time, so its weights depend on machine speed. Check the licences of the datasets and pretrained weights before redistribution.
