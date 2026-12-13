# PAN 2 World Model: Colab Playground

A Google Colab notebook for running **PAN 2**, an open 29B-parameter foundation world model from the [Institute of Foundation Models (IFM)](https://ifm.ai/pan/) at MBZUAI, on your own Colab GPU.

Unlike a standard text-to-video generator that aims for pretty visuals, a world model simulates **how a physical scene changes in response to an action or "what if" scenario**. It keeps track of action timing, physics and camera viewpoint, so people or AI agents can preview outcomes before acting.

📓 **Notebook:** [`PAN2_Colab_Playground.ipynb`](PAN2_Colab_Playground.ipynb)

---

## Requirements

- **Google Colab** with a paid plan (Colab Pro / Pro+ or a Google AI plan with Colab compute)
- **GPU:** H100 or A100 (80 GB), with **High-RAM** enabled
- **Disk:** at least 120 GB free (the model download is about 80 GB)

## Quick start

1. Open the notebook in Colab: **File > Upload notebook**.
2. Go to **Runtime > Change runtime type**, select **H100** or **A100**, and turn on **High-RAM**.
3. Run the cells **in order**, from top to bottom.
4. Edit the `IDEA` text in Step 5 and re-run that cell for each new scenario.
5. When you're finished, save your videos, then go to **Runtime > Disconnect and delete runtime** (an idle GPU still uses compute units).

## How the notebook works

| Step | What it does |
|---|---|
| **1. Hardware check** | Checks the assigned GPU, system RAM and free disk space (`nvidia-smi`, `psutil`, `shutil`). |
| **2. Dependencies** | Installs Hugging Face `diffusers` (from GitHub), `transformers`, `accelerate`, `huggingface_hub`, IFM's `pan2-guardrail` safety package and `imageio` / `imageio-ffmpeg`. |
| **3. Model loading** | Loads `IFM/PAN2` in bfloat16 with `ModularPipeline`. Automatic GPU/CPU offloading (`ComponentsManager`) is the main path, with direct CUDA loading as a fallback. |
| **4. Prompt rewriter** | Pulls IFM's prompt-rewriting instructions and uses Colab's built-in `google.colab.ai` model to turn a plain-English idea into a structured, time-stamped scene and action description. |
| **Optional: photo upload** | Upload a starting image (`START_IMAGE`) for image-to-video simulation instead of text-only. |
| **5. Simulation** | Generates an `.mp4` clip (24 FPS, up to 20 seconds, `4n + 1` frames) and saves a matching `.json` file with the original idea, the structured caption, the duration and the step count. |
| **6. Save to Drive** | Mounts Google Drive and copies the `.mp4` and `.json` files to `MyDrive/PAN2_videos` before you disconnect. |

## The two-part architecture behind PAN 2

PAN 2 splits simulation into two stages:

1. **Conceptual reasoning:** a language model (here, Colab's built-in AI model with IFM's prompt rewriter) turns your scenario and action into a time-stamped sequence of events, actor actions and camera motion.
2. **Perceptual simulation:** the 29B-parameter diffusion backbone (`IFM/PAN2`), paired with a text encoder and a video VAE decoder, generates the video and decodes it into frames.

## Performance (tested)

Measured on a Colab **A100 80 GB High-RAM** runtime:

| | |
|---|---|
| First-time setup (install + model download) | ~30 minutes |
| Speed per quality step | ~14.6 seconds |
| One 5-second clip (30 steps) | ~11–12 minutes |
| Compute unit usage | ~13 units per hour (~2.6 units per clip) |

**To go faster:** lower `STEPS` (e.g., 20), keep clips short, or queue several ideas in one cell so the GPU never sits idle.

## Troubleshooting

- **Red `datasets ... huggingface-hub` error during install:** a harmless version warning. The notebook doesn't use `datasets`, so ignore it.
- **`credential propagation was unsuccessful` in Step 6:** Google Drive sign-in failed, often because Colab and Drive are signed in with different Google accounts. Download the videos directly instead:
  ```python
  !zip -j /content/pan2_videos.zip /content/pan2_*.mp4 /content/pan2_*.json
  from google.colab import files
  files.download("/content/pan2_videos.zip")
  ```
- **`NameError: name 'pipe' is not defined`:** the session was reset. Re-run Steps 2–4.

## Resources

- [PAN 2 on Hugging Face](https://huggingface.co/IFM/PAN2)
- [PAN 2 code on GitHub](https://github.com/ifm-ai/PAN2)
- [PAN 2 tech blog](https://ifm.ai/blog/pan2/)

## Credits & license

PAN 2 is developed by the Institute of Foundation Models (IFM) at MBZUAI, and its code is released under the Apache 2.0 license. This notebook is an independent project and is not affiliated with or endorsed by IFM. IFM's safety checker is on by default and may block some prompts or videos.
