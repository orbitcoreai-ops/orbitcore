# OrbitCore AI

The AI that stays on your PC. OrbitCore AI puts a team of AI models on your own Windows computer. You ask, and the right
one answers. You need no account.

**[Download for Windows](https://github.com/orbitcoreai-ops/orbitcore/releases/latest)** · [orbitcoreai.app](https://orbitcoreai.app)

![OrbitCore AI writing code on a Windows PC](https://orbitcoreai.app/img/app-code.webp)

## What it does

- Answers everyday questions, writes emails and translates.
- Answers questions about your own files and names the file and the page.
- Works on your code. It starts out asking before each change.
- Makes pictures.
- Works offline once the models are downloaded.

## What you need

- Windows 11 and 16 GB of memory. With 8 GB only the smallest model runs.
- A graphics card with 6 GB for making pictures, or 8 GB for the coder.
- Disk space for the models you choose. Chat opens after the first 3.4 GB, the Essentials take about 12 GB, and all the suggested models together about 46 GB.

The installer is 69 MB. The app then looks at your PC and asks which models you want.

## Which model for 8 GB of graphics memory?

We ran the four chat models on one PC with an RTX 4060 (8 GB) and 32 GB of memory: 40 short questions, each asked three
times, with no web access and no calculator.

| Model | Right answers | Tokens a second | Graphics memory |
|---|---|---|---|
| Qwen3.5 2B | 100 of 120 | 126 | 1.3 GB |
| Qwen3.5 4B | 109 of 120 | 66 | 3.1 GB |
| Qwen3.5 9B | 115 of 120 | 43 | 5.0 GB |
| Qwen3.6 35B-A3B | 120 of 120 | 18 | 5.4 GB, the rest in normal memory |

The questions are our own and few, so small differences can be chance.
[How we tested, and what each model got wrong](https://orbitcoreai.app/8gb-ai-models)

## Guides

Tested on our PC, mistakes included: [AI without a graphics card](https://orbitcoreai.app/ai-without-graphics-card) · [Pictures](https://orbitcoreai.app/offline-ai-image-generator) · [Code](https://orbitcoreai.app/offline-ai-coding-assistant) · [Recordings to text](https://orbitcoreai.app/transcribe-audio-offline)

[Run AI offline, step by step](https://orbitcoreai.app/run-ai-offline) · [Can my PC run it?](https://orbitcoreai.app/can-my-pc-run-ai) · [Ask about a PDF](https://orbitcoreai.app/ask-ai-about-pdf) · [Translate offline](https://orbitcoreai.app/translate-offline) · [Compared with LM Studio, Jan, Ollama and GPT4All](https://orbitcoreai.app/local-ai-apps)

The app is in English, but it answers in other languages too. The first guide is also in [Español](https://orbitcoreai.app/ia-sin-internet), [Deutsch](https://orbitcoreai.app/ki-offline-nutzen), [Français](https://orbitcoreai.app/ia-hors-ligne) and [Português](https://orbitcoreai.app/ia-offline-no-pc).

## What is in this repository

The installer, not the source code of the app. The open-source parts and the AI models belong to their makers and come
with their own licences. The app lists them under Settings > About > "Licences and credits".

## Questions and problems

Write to orbitcoreai@gmail.com. In the app, Settings > About > "Report a problem" puts together what helps to find the
cause. You can read it before you send it.

Answers are made by AI and can be wrong. Check what matters.
