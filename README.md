<!-- ===================== Paper header (shown first on GitHub) ===================== -->

# Physics-Constrained Diffusion Model for High-Quality Fourier Single-Pixel Imaging at Extremely Low Sampling Rates

Fourier single-pixel imaging (FSPI) suffers from severe image degradation at extremely low sampling rates because only a limited number of low-frequency Fourier coefficients can be acquired, making the recovery of fine textures and structural details highly challenging. Here, we propose a physics-constrained diffusion reconstruction method for FSPI under extreme low sampling rates. Built upon an image restoration stochastic differential equation (IR-SDE), the proposed method models the restoration process from low-quality under sampled observations to high-quality reconstructions. To enforce measurement fidelity, the measured low-frequency Fourier spectrum is incorporated into the reverse diffusion process as a physics-consistency prior, and each iterative estimate is calibrated through Fourier-domain projection and replacement. This design ensures consistency with the acquired measurements while promoting the recovery of missing high-frequency components. In addition, a trajectory-constrained maximum-likelihood objective is introduced to stabilize the reverse restoration path. Experiments on animal and coin datasets demonstrate that, at sampling rates of 1%-5%, the proposed method consistently outperforms conventional FSPI, U-Net, and IR-SDE in both visual quality and quantitative metrics. In particular, on the simulated coin dataset, the proposed method achieves a mean PSNR/SSIM of 32.53 dB/0.85 at a sampling rate of 1%. Real-system experiments further demonstrate the practical feasibility and robustness of the proposed method for FSPI in different imaging scenarios.

**Overview (Pipeline)**

![Pipeline](figs/绘图13.png)

**Results**

![Results-1](figs/绘图10.png)

![Results-2](figs/绘图14.png)

---

## Acknowledgement

This repository includes code derived from **Image Restoration SDE (IR-SDE / Refusion)** by **Ziwei Luo** and contributors, licensed under the **MIT License** (see `LICENSE`).
Per the MIT License, the copyright and permission notice must be included in all copies or substantial portions of the Software.

# Image Restoration SDE (IR-SDE / Refusion)

Official PyTorch implementation for:

- **IR-SDE (ICML 2023)**: [Image Restoration with Mean-Reverting Stochastic Differential Equations](https://proceedings.mlr.press/v202/luo23b.html)
- **Refusion (CVPRW 2023)**: [Refusion](https://arxiv.org/abs/2304.08291)
- **Project page**: <https://algolzw.github.io/ir-sde/index.html>

This workspace includes small fixes to make `codes/config/deblurring/{train.py,test.py}` runnable on **Windows** and in **CPU-only** environments (no CUDA).

---

## Install

```bash
python -m pip install -r requirements.txt
```

Quick check:

```bash
python -c "import cv2, numpy, torch; print('cv2', cv2.__version__); print('numpy', numpy.__version__); print('torch', torch.__version__)"
```

---

## Deblurring

### Train

1) Edit dataset paths in:

- `codes/config/deblurring/options/train/refusion.yml` (or `ir-sde.yml`)
  - `datasets.train.dataroot_LQ` / `datasets.train.dataroot_GT`
  - `datasets.val.dataroot_LQ` / `datasets.val.dataroot_GT`

2) Run from repo root:

```bash
python codes\config\deblurring\train.py -opt codes\config\deblurring\options\train\refusion.yml --launcher none
```

Outputs go to `experiments/deblurring/<exp_name>/`.

### Test / Inference (folder input)

```bash
python codes\config\deblurring\test.py ^
  -opt codes\config\deblurring\options\test\refusion.yml ^
  --input_root <input_image_folder> ^
  --save_root <output_folder>
```

Optional:

- `--gt_root <gt_folder>`: compute PSNR/SSIM if GT exists

---

## Common issues

- **`No module named 'cv2'`**: re-run `python -m pip install -r requirements.txt`
- **`Torch not compiled with CUDA enabled`**: you installed CPU torch; this repo runs on CPU by default
- **`... is not a valid directory`**: your `dataroot_*` in yml points to a non-existing path

---

## Citation

```bibtex
@article{luo2023image,
  title={Image Restoration with Mean-Reverting Stochastic Differential Equations},
  author={Luo, Ziwei and Gustafsson, Fredrik K and Zhao, Zheng and Sj{\"o}lund, Jens and Sch{\"o}n, Thomas B},
  journal={International Conference on Machine Learning},
  year={2023},
  organization={PMLR}
}

@inproceedings{luo2023refusion,
  title={Refusion: Enabling Large-Size Realistic Image Restoration with Latent-Space Diffusion Models},
  author={Luo, Ziwei and Gustafsson, Fredrik K and Zhao, Zheng and Sj{\"o}lund, Jens and Sch{\"o}n, Thomas B},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops},
  pages={1680--1691},
  year={2023}
}
```
