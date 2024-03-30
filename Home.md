# Tiled Diffusion & VAE extension for sd-webui

The extension helps you to **generate or upscale large images (≥2K) with limited VRAM (≤6GB)** via the following techniques:

- Reproduced SOTA Tiled Diffusion methods
  - [Mixture of Diffusers](https://github.com/albarji/mixture-of-diffusers)
  - [MultiDiffusion](https://multidiffusion.github.io)
  - [Demofusion](https://github.com/PRIS-CV/DemoFusion)
- Our original Tiled VAE method
- My original Tiled Noise Inversion method


### Features

- Core
  - [x] [Tiled VAE](#tiled-vae)
  - [x] [Tiled Diffusion: txt2img generation for ultra-large image](#tiled-diff-txt2img)
  - [x] [Tiled Diffusion: img2img upscaling for image detail enhancement](#tiled-diff-img2img)
  - [x] [Regional Prompt Control](#region-prompt-control)
  - [x] [Tiled Noise Inversion](#tiled-noise-inversion)
- Advanced
  - [x] [ControlNet support]()
  - [x] [StableSR support](https://github.com/pkuliyi2015/sd-webui-stablesr)
  - [x] [SDXL support](experimental)
  - [x] [Demofusion support]()

👉 Quickstart Tutorial: [Tutorial for multidiffusion upscaler for automatic1111](https://civitai.com/models/34726), thanks to [@PotatoBananaApple](https://github.com/pkuliyi2015/multidiffusion-upscaler-for-automatic1111/discussions/120) 🎉


### Installation

⚪ install from Official Market

- Open Automatic1111 WebUI -> Click Tab "Extensions" -> Click Tab "Available" -> Find "[TiledDiffusion with Tiled VAE]" -> Click "Install"

⚪ install from git URL

- Open Automatic1111 WebUI -> Click Tab "Extensions" -> Click Tab "Install from URL" -> type in https://github.com/pkuliyi2015/multidiffusion-upscaler-for-automatic1111.git -> Click "Install" 

![installation](https://github.com/pkuliyi2015/multidiffusion-img-demo/blob/master/installation.png?raw=true)


### License

Great thanks to all contributors! 🎉🎉🎉  
This work is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]
[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

