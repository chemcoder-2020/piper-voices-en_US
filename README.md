# Piper Voices — en_US mirror

Mirror of the `en/en_US` folder from [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) (Hugging Face), cloned via direct file download — GitHub has no HF repo-clone, so files are stored with Git LFS.

- Source: https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US
- Voices (19 ONNX models): amy (low/medium), arctic, bryce, danny, hfc_female, hfc_male, hifi_tts_92, joe, john, kathleen (low/medium), kristin, kusal, l2arctic, lessac (low/medium/high), libritts (high, multi-speaker)
- 920 files, ~1.43 GB total. `.onnx` and sample `.mp3` files are tracked with Git LFS (see `.gitattributes`).
- License: see each voice's `MODEL_CARD` in its folder (Piper voices are typically MIT; verify per-voice before redistributing).

Clone with LFS:
```bash
git lfs install
git clone https://github.com/chemcoder-2020/piper-voices-en_US.git
```
