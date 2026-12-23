# PeleVideoEditor: speech and translation parts

These files belong to [PeleVideoEditor](https://app.pelegsoft.com/pve/), a video editor for Windows. **You do not need to download them by
hand.** The program offers the one it needs, shows how big it is, downloads it after you agree, checks its signature and installs it
(Help > Subtitles, transcription and translation).

Each `.pvepack` is signed. The program refuses a file that was changed. By hand: download one, and choose "Install from a file" in the same window.

| Part | What it is for | What is in it | Licence |
|---|---|---|---|
| hebrew | Hebrew speech and spelling | [ivrit.ai Whisper large-v3-turbo](https://huggingface.co/ivrit-ai) (5 bits), [DictaBERT](https://huggingface.co/dicta-il/dictabert) (converted to CTranslate2, 8 bits) | Apache-2.0, CC-BY-4.0 |
| exact | Hebrew speech, the most exact | [ivrit.ai Whisper large-v3](https://huggingface.co/ivrit-ai) (8 bits) | Apache-2.0 |
| world | Speech in other languages | [Whisper large-v3-turbo](https://github.com/openai/whisper) (8 bits) | MIT |
| english | Hebrew and English translation | [OPUS-MT](https://github.com/Helsinki-NLP/Opus-MT) Hebrew to English and English to Hebrew (converted to CTranslate2) | CC-BY-4.0, Apache-2.0 |
| languages | Translation of 14 languages | [M2M-100 418M](https://github.com/facebookresearch/fairseq) (converted to CTranslate2) | MIT |
| nvidia | Faster on an NVIDIA card | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) with CUDA, and NVIDIA's CUDA runtime libraries | MIT, [NVIDIA CUDA EULA](https://docs.nvidia.com/cuda/eula/) (redistributable files) |

Everything runs on the user's own computer.
