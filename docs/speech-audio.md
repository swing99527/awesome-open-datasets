# 🔊 语音 & 音频数据集深度指南

---

## 🎙️ 语音识别 (ASR)

| 数据集 | 规模 | 商业价值 | 许可证 | 下载 |
|--------|------|---------|--------|------|
| **Mozilla Common Voice** | 2万+h/100+语言 | ⭐⭐⭐⭐⭐ | CC0 ✅ | [commonvoice.mozilla.org](https://commonvoice.mozilla.org/) |
| **LibriSpeech** | 1000h英语 | ⭐⭐⭐⭐⭐ | CC BY 4.0 ✅ | [openslr.org/12](https://www.openslr.org/12) |
| **People's Speech** | 3万+h英语 | ⭐⭐⭐⭐ | CC BY-SA ✅ | [mlcommons.org](https://mlcommons.org/datasets/peoples-speech/) |
| **GigaSpeech** | 1万h英语/多源 | ⭐⭐⭐⭐ | Apache 2.0 ✅ | [github.com](https://github.com/SpeechColab/GigaSpeech) |
| **TED-LIUM v3** | 452h | ⭐⭐⭐ | CC BY-NC-ND | [openslr.org](https://www.openslr.org/51/) |
| **AISHELL-1 (中文)** | 178h | ⭐⭐⭐⭐ | Apache 2.0 ✅ | [openslr.org](https://www.openslr.org/33/) |
| **WenetSpeech (中文)** | 1万+h | ⭐⭐⭐⭐⭐ | CC BY 4.0 ✅ | HF |

---

## 🔊 音频事件 & 环境音

| 数据集 | 规模 | 商业价值 | 场景 |
|--------|------|---------|------|
| **AudioSet** | 200万+/632类/10秒 | ⭐⭐⭐⭐⭐ | 通用音频理解 |
| **ESC-50** | 2000条/50类 | ⭐⭐⭐ | 环境声分类入门 |
| **UrbanSound8K** | 8732条/10类 | ⭐⭐⭐ | 城市噪声分析 |
| **FSD50K** | 5.1万条/200类 | ⭐⭐⭐⭐ | Freesound音频事件 |
| **DCASE Challenges** | 年度更新 | ⭐⭐⭐⭐ | 声学场景/事件检测 |

---

## 🗣️ 说话人识别 & 情感

| 数据集 | 规模 | 商业价值 | 场景 |
|--------|------|---------|------|
| **VoxCeleb 1&2** | 7000+说话人/百万+话语 | ⭐⭐⭐⭐⭐ | 声纹识别/验证 |
| **VoxConverse** | 多人对话 | ⭐⭐⭐⭐ | 说话人分离 |
| **IEMOCAP** | 12h/6类情感 | ⭐⭐⭐⭐ | 语音情感分析 |
| **RAVDESS** | 7356条/8类情感 | ⭐⭐⭐ | 多模态情感 |

---

## 🎵 音乐 & 语音合成

| 数据集 | 商业价值 | 场景 |
|--------|---------|------|
| **LJSpeech** | ⭐⭐⭐⭐ | 英语TTS/单说话人 |
| **VCTK** | ⭐⭐⭐⭐ | 多说话人TTS/多口音 |
| **MusicNet** | ⭐⭐⭐ | 音乐分析/转录 |
| **NSynth** | ⭐⭐⭐ | 音色合成 |

### 💼 商业落地建议
- **语音助手/客服**：Common Voice + WenetSpeech → 多语言ASR
- **会议纪要**：VoxConverse → 说话人分离 + ASR
- **安防**：AudioSet → 异常声音检测（玻璃破碎/枪声）
- **智能客服质检**：IEMOCAP → 通话情绪分析

---

[← 返回主页](../README.md)
