# 02 — On-device AI stack for Sorted / Circuit

Research date: 2026-12-16. Sources are given inline. **[Unverified]** marks claims we could not confirm from a primary source. No numbers here are extrapolated. Every figure is quoted from the cited page, and the device or quant is named wherever the source names it.

---

## 0. TL;DR

- **Fastest working path for Round 2:** use **Google LiteRT-LM (Kotlin)** with **Gemma 4 E2B** (`.litertlm`) on the **GPU backend**. Tools are declared with `@Tool` annotations, and the app runs them itself (`automaticToolCalling = false`). For voice, start with **Android's on-device speech recognition** (or Gemma 4's built-in audio input, for clips of 30 s or less). For speech output, use the **Android `TextToSpeech`** engine with Hindi and Marathi voices installed offline. Store data with **SQLCipher + Room**. Skip the wake word and use push-to-talk.
- **Avoid the NPU for the prototype.** No runtime we found lists the iQOO 16's chip (Snapdragon 8 Elite Extreme Gen 6, SM8975) as a supported NPU target. Details are in §1 and §9.
- **Hindi quality is the biggest unknown.** We found no published Hindi benchmarks for Gemma 4 or Qwen3.5 small models. Plan an evaluation of 30–50 Hindi, Marathi and Hinglish prompts on Day 1.

---

## 1. Target device: iQOO 16

| Item | What sources say |
|---|---|
| SoC | Snapdragon 8 Elite Extreme Gen 6, 2 nm ([FoneArena](https://www.fonearena.com/blog/?p=493703)). The Extreme part is **SM8975**; the standard Gen 6 is SM8950 ([Droid-Life](https://www.droid-life.com/2026/09/22/qualcomms-new-chips-include-snapdragon-8-elite-extreme-gen-6/), [Beebom](https://gadgets.beebom.com/guides/snapdragon-8-elite-extreme-gen-6-vs-snapdragon-8-elite-gen-6-benchmarks-specs)) |
| GPU | Adreno 850, plus a separate Q4 gaming chip ([FoneArena](https://www.fonearena.com/blog/?p=493703)) |
| NPU | Hexagon NPU with a new "Element Accelerator" for transformer workloads. Qualcomm claims it is 35% faster on the Extreme part, with up to 33% better performance per watt ([Qualcomm product page](https://www.qualcomm.com/smartphones/products/8-series/snapdragon-8-elite-extreme-gen-6-mobile-platform), [GSMArena](https://www.gsmarena.com/qualcomm_outlines_the_improvements_in_the_snapdragon_8_elite_gen_6_pros_new_npu-news-74569.php)). Reports say the Extreme part has larger shared NPU memory than the standard Gen 6 ([Beebom](https://gadgets.beebom.com/guides/snapdragon-8-elite-extreme-gen-6-vs-snapdragon-8-elite-gen-6-benchmarks-specs)). We found **no tokens/sec figure** for this chip. The Hexagon ISA version (e.g. "v83") is **[Unverified]**. |
| RAM | China model: 12 GB or 16 GB LPDDR5X Ultra ([FoneArena](https://www.fonearena.com/blog/?p=493703)). **India RAM options are unannounced** ([91mobiles](https://www.91mobiles.com/hub/iqoo-16-snapdragon-8-elite-gen-6-india-launch-soon-specs/)) |
| OS / battery / cooling | Android 17 / OriginOS 7; 8,400 mAh; 8,500 mm² vapor chamber ([FoneArena](https://www.fonearena.com/blog/?p=493703)) |
| India launch | Reports conflict: mid-December 2026 or January 2027 ([Beebom](https://gadgets.beebom.com/news/iqoo-16-india-launch-confirmed-at-imc-2026), [Digit](https://www.digit.in/news/mobile-phones/iqoo-16-leaks-price-in-india-launch-timeline-specs-and-everything-we-know.html)). **Confirm we physically have a unit for Dec 16–20.** |

---

## 2. LLM runtimes on Android

| Runtime | Maturity | Kotlin effort | NPU on iQOO 16? | Function calling / JSON | License |
|---|---|---|---|---|---|
| **Google LiteRT-LM** | Kotlin API marked "Stable"; latest release v0.20.0 ([GitHub](https://github.com/google-ai-edge/LiteRT-LM)) | **Lowest.** Add `com.google.ai.edge.litertlm:litertlm-android`, then `Engine(EngineConfig(modelPath, Backend.GPU()))` → `createConversation` → `sendMessageAsync` (Flow) ([Android guide](https://developers.google.com/edge/litert-lm/android)) | The NPU guide lists only Qualcomm **SM8750/SM8650/SM8550**, with Gemma3-1B prebuilt models ([NPU guide](https://developers.google.com/edge/litert/next/litert_lm_npu)). Gemma 4 E2B has NPU builds only for QCS8275 and SM8750 ([HF](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm), [bucket listing](https://huggingface.co/buckets/cKernel/gemma-4)). **No SM8975 build.** CPU and GPU builds are generic. | `@Tool`/`@ToolParam` on a `ToolSet` class or an `OpenApiTool`; `automaticToolCalling = false` gives you manual control ([Android guide](https://developers.google.com/edge/litert-lm/android)). Google says LiteRT-LM has "constrained decoding for structured, predictable outputs" ([Gemma 4 agentic blog](https://developers.googleblog.com/bring-state-of-the-art-agentic-skills-to-the-edge-with-gemma-4/)). The Kotlin API for JSON-schema constraints is **[Unverified]**. | Apache-2.0 |
| **Qualcomm GenieX** (successor to Genie) | "Developer Preview", Android SDK 0.10.0 ([README](https://raw.githubusercontent.com/qualcomm/GenieX/main/README.md)). AI Hub model cards say Genie "will be deprecated soon" ([HF Llama-3.2-3B](https://huggingface.co/qualcomm/Llama-v3.2-3B-Instruct)) | Medium. Gradle `com.qualcomm.qti:geniex-android:0.10.0`. It runs GGUF (llama.cpp) or per-chipset AI Hub bundles (QAIRT) ([README](https://raw.githubusercontent.com/qualcomm/GenieX/main/README.md)) | Lists only "Snapdragon 8 Elite and 8 Elite Gen 5" for Android. **Gen 6 is not listed.** QAIRT bundles are compiled per chipset. | Not mentioned in the README | BSD-3-Clause plus Qualcomm terms |
| **llama.cpp** | Mature on CPU. OpenCL backend for Adreno ([Qualcomm blog](https://www.qualcomm.com/developer/blog/2024/11/introducing-new-opn-cl-gpu-backend-llama-cpp-for-qualcomm-adreno-gpu)); the docs verify Adreno 830 ([OPENCL.md](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/docs/backend/OPENCL.md)). Hexagon backend is "experimental" ([Snapdragon README](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/docs/backend/snapdragon/README.md)) | Medium–high. No official AAR; you use the NDK/CMake plus a JNI bridge, or third-party wrappers such as Llamatik and kotlinllamacpp ([search summary](https://github.com/llamatik/Llamatik/wiki), [kotlinllamacpp](https://github.com/ljcamargo/kotlinllamacpp)) | Hexagon libs built for **v73/v75/v79/v81** only. Each NPU session has about 3.5 GB of address space ([Snapdragon README](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/docs/backend/snapdragon/README.md)). Gen 6 support is **[Unverified]**. Adreno 850 on OpenCL is **[Unverified]**. | **Best JSON control:** GBNF grammars, plus JSON-schema → grammar conversion (`json_schema`, `response_format`). Some schema features are unsupported (`prefixItems`, nested `$ref`, etc.), and grammars have known slowdowns ([grammars README](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)) | MIT |
| **ExecuTorch** | Docs at v1.6. Qualcomm QNN backend has a Llama 3 3B Android tutorial, but it needs a 16 GB device and "the export takes a few hours" ([PyTorch docs](https://docs.pytorch.org/executorch/1.6/llm/build-run-llama3-qualcomm-ai-engine-direct-backend.html)) | High | Per-SoC QNN compilation; Gen 6 support is **[Unverified]** | Not documented for Android **[Unverified]** | BSD |
| **ONNX Runtime GenAI** | Supports the QNN EP. Docs emphasise Windows/Linux ARM64 for QNN ([ORT GenAI](https://raw.githubusercontent.com/microsoft/onnxruntime-genai/main/README.md)). An Android AAR exists ([Arm learning path](https://learn.arm.com/learning-paths/mobile-graphics-and-gaming/build-android-chat-app-using-onnxruntime/3-build-onnxruntime-generate-api/)) | High: no official Kotlin examples found | QNN on Android **[Unverified]** | Tool calling via LLGuidance-constrained decoding (JSON schema / Lark) ([README](https://raw.githubusercontent.com/microsoft/onnxruntime-genai/main/README.md)) | MIT |
| **MLC LLM** | OpenCL on Adreno is supported ([GitHub](https://github.com/mlc-ai/mlc-llm/)). No 2026 Android release notes found | High (TVM compile step) | GPU only | Android JSON mode **[Unverified]** | Apache-2.0 |
| **Nexa SDK** | Android SDK "Beta" ([docs](https://docs.nexa.ai/en/nexa-sdk-android/overview)) | Medium | NPU on 8 Elite and 8 Elite Gen 5 per the docs; Gen 6 is **[Unverified]** | Function calling is listed in the README; on Android it is **[Unverified]** ([GitHub](https://github.com/NexaAI/nexa-sdk)) | Mixed **[Unverified]** |
| **ML Kit GenAI Prompt API (Gemini Nano)** | Alpha/beta. The device list includes iQOO 13 and vivo X300, **not iQOO 16** ([ML Kit GenAI](https://developers.google.com/ml-kit/genai)) | Lowest, but only if supported | AICore-managed | Not an open model | Proprietary |

**Verdict:** LiteRT-LM is the only option that combines a stable Kotlin API, built-in tool calling, prebuilt Gemma 4 files and a working GPU path. llama.cpp is the fallback if we need hard grammar-constrained JSON or want to run Qwen or Llama GGUFs.

---

## 3. Small models: Hindi, tool calling and JSON

| Model | Size | On-device file | Context | Tool use | License | Hindi / Indic evidence |
|---|---|---|---|---|---|---|
| **Gemma 4 E2B-it** | 2.3B effective / 5.1B with embeddings ([HF](https://huggingface.co/google/gemma-4-E2B-it)) | 2,583 MB generic `.litertlm` with mixed 2/4/8-bit weights ([litert-community](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)) | 128K (model); up to 32K in the LiteRT build ([litert-community](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)) | "Native support for structured tool use" | Apache-2.0 | 35+ languages out of the box, 140+ pre-trained; MMMLU 67.4%. **Audio input (ASR) for clips of 30 s or less**; FLEURS 0.09 (language unspecified) ([HF](https://huggingface.co/google/gemma-4-E2B-it)). Hindi is not named. **[Unverified]** |
| **Gemma 4 E4B-it** | 4.5B effective / 8B ([HF](https://huggingface.co/google/gemma-4-E4B-it)) | 3.65 GB ([LiteRT-LM Gemma 4](https://developers.google.com/edge/litert-lm/models/gemma-4)) | 128K | Yes | Apache-2.0 | MMMLU 76.6%; audio ASR. Hindi is not named. **[Unverified]** |
| **Qwen3.5-4B / 2B** | 4B (5B including the vision encoder) ([HF](https://huggingface.co/Qwen/Qwen3.5-4B)) | Q4_0 GGUF via unsloth ([Qualcomm HF](https://huggingface.co/qualcomm/Qwen3.5-2B)); size not stated | 262,144 | "Excels in tool calling" (`qwen3_coder` parser). The 4B model thinks by default, so turn that off. | Apache-2.0 | "201 languages and dialects"; 4B scores MMMLU 76.1, MMLU-ProX 71.5, INCLUDE 71.0 ([HF](https://huggingface.co/Qwen/Qwen3.5-4B)). Hindi is not named. |
| **Qwen3-1.7B** | 1.7B | AI Hub w4a16 / q4_0 ([Qualcomm HF](https://huggingface.co/qualcomm/Qwen3-1.7B)) | — | Yes | Apache-2.0 | "100+ languages" ([HF](https://huggingface.co/qwen/Qwen3-1.7B)) |
| **Llama-3.2-3B-Instruct** | 3B | AI Hub w4/w4a16 (you must export it yourself) ([Qualcomm HF](https://huggingface.co/qualcomm/Llama-v3.2-3B-Instruct)) | — | Yes | Llama license | **BFCL-Hi 33.81, IFEval-Hi 40.80, MT-Bench-Hi 5.14** ([arXiv 2508.19831](https://arxiv.org/html/2508.19831v1)) |
| **Nemotron-4-Mini-Hindi-4B-Instruct** | 4B | GGUF availability **[Unverified]** | — | Yes | License **[Unverified]** | **Best published small-model Hindi scores: BFCL-Hi 52.82, IFEval-Hi 51.65, MT-Bench-Hi 6.01** ([arXiv 2508.19831](https://arxiv.org/html/2508.19831v1)) |
| **FunctionGemma 270M** | 270M | `.litertlm` ([LiteRT-LM guide](https://developers.google.com/edge/litert-lm/android)) | — | Purpose-built. Mobile-actions accuracy went from 58% base to 85% fine-tuned ([model card, zh-TW](https://ai.google.dev/gemma/docs/functiongemma/model_card?hl=zh-TW)). Not meant as a chat model. | Gemma terms | English-centric **[Unverified]** |
| **Sarvam** | 30B / 105B open (Apache-2.0) ([TechCrunch](https://techcrunch.com/2026/02/18/indian-ai-lab-sarvams-new-models-are-a-major-bet-on-the-viability-of-open-source-ai/)); Sarvam-M is 24B | Too large for a phone | 32K (30B) | — | Apache-2.0 | Indic-first, but no phone-sized LLM has open weights. Sarvam Edge is ASR/TTS/translation only, without a public SDK (see §4) |

**Takeaway:** the only head-to-head Hindi function-calling data (BFCL-Hi) covers older models. It shows that small general models land around 33–34, while a Hindi-tuned 4B model reaches about 53 ([arXiv 2508.19831](https://arxiv.org/html/2508.19831v1)). Gemma 4 and Qwen3.5 have **no published Hindi tool-calling numbers**, so we must measure them ourselves.

---

## 4. On-device speech-to-text: Hindi, Marathi, English, Hinglish

| Option | Languages | Accuracy evidence | Latency evidence | Integration |
|---|---|---|---|---|
| **Android `SpeechRecognizer` on-device** (API 31+) | Query `RecognitionSupport` at runtime ([docs](https://developer.android.com/reference/android/speech/RecognitionSupport)). hi-IN offline works in one anecdotal Hinglish test ([HackerNoon](https://hackernoon.com/testing-androids-on-device-speech-recognition-with-hindi-english-code-switching)) | None official | — | Trivial. **Availability on OriginOS is [Unverified].** |
| **ML Kit GenAI Speech Recognition** (beta, `com.google.mlkit:genai-speech-recognition:1.0.0-beta1`) | Basic mode: hi-IN (beta) on API 31+. Advanced mode: hi-IN (beta) on Gemini Nano devices, including **SM8975** chipsets. **mr-IN and en-IN are not listed** ([docs](https://developers.google.com/ml-kit/genai/speech-recognition/android)) | 8.0–9.0% WER on FLEURS for Google's speech models, language unspecified ([Google blog](https://developers.googleblog.com/en/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/)) | About 300 ms for 3 s of speech, device unnamed (same blog) | Easy. Needs AICore and a first-time model download. |
| **Gemma 4 E2B/E4B audio input** | Multilingual ASR, clips of 30 s or less ([HF](https://huggingface.co/google/gemma-4-E2B-it)) | Hindi/Marathi **[Unverified]** | — | Already inside LiteRT-LM (`audioBackend`) ([guide](https://developers.google.com/edge/litert-lm/android)). One model handles both transcription and understanding. |
| **AI4Bharat IndicConformer 600M** | 22 Indian languages, hybrid CTC/RNNT, MIT ([HF](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual)) | A third-party Hindi fine-tune reports 12.09% average WER with KenLM ([HF](https://huggingface.co/Abhay-Verma031/indic-conformer-600m)) | Community int8 ONNX is 0.62 GB ([HF](https://huggingface.co/yashwork-byte/indic-conformer-600m-int8-onnx)) | Medium: ONNX Runtime plus custom decoding. Sherpa-onnx support is **[Unverified]**. |
| **IndicWhisper (Vistaar)** | 12 languages incl. Hindi and Marathi, MIT | **Hindi average WER 13.6%** (vs Google STT 23.9%, Azure 20.0%); **Marathi average 18.2%** ([Vistaar](https://github.com/AI4Bharat/vistaar)). These are 2023 benchmarks. | Medium-sized checkpoint; phone latency **[Unverified]** | Medium–high: convert to whisper.cpp |
| **Whisper (OpenAI) / whisper.cpp** | 99 languages **[Unverified]** | Hindi WER is worse than IndicWhisper on Vistaar ([Vistaar paper](https://arxiv.org/pdf/2305.15386)) | Qualcomm Whisper-Small-Quantized: encoder about 28 ms on the 8 Elite Gen 5 NPU, decoder 4–5 ms per step (summary of [Qualcomm HF](https://huggingface.co/qualcomm/Whisper-Small-Quantized)) | Medium |
| **Sarvam Edge ASR** | 10 Indian languages, auto language ID | "Competitive" on Vistaar, no numbers given | 74M params, about 294 MB; **RTF ≈ 0.12 on Snapdragon 8 Gen 3** ([Sarvam blog](https://www.sarvam.ai/blogs/sarvam-edge/)) | **No public SDK or weights** (same page) |
| **Vosk** | `vosk-model-small-hi-0.22` is 44.5 MB ([HF mirror](https://huggingface.co/rhasspy/vosk-models/tree/e7ac2109d134b5f2404ba95389b2fb51916d4cab/hi)) | WER **[Unverified]** | — | Easy, but older technology |
| **Moonshine / Parakeet-TDT-0.6B-v3** | Listed as community or bundled ASR in AI Edge Gallery ([Google blog](https://developers.googleblog.com/en/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/)) | Hindi support **[Unverified]** | — | — |

---

## 5. On-device text-to-speech: Hindi and Marathi

- **Android `TextToSpeech` with the Google engine** (now "Speech Recognition & Synthesis", `com.google.android.tts`). Marathi (India) is listed for Google TTS ([TalkBack languages](https://support.google.com/accessibility/android/answer/11101402?hl=en)). Hindi is in the engine's language list ([APKMirror](https://www.apkmirror.com/apk/google-inc/google-text-to-speech-engine/google-text-to-speech-engine-3-8-14-release/google-text-speech-3-8-14-android-apk-download/)). Voice data must be installed for offline use. **This is the zero-effort option.** Whether the Google engine is preinstalled on OriginOS is **[Unverified]**.
- **ML Kit GenAI Text-to-Speech:** a few-step diffusion model. Google reports about 100 ms to first audio, with 8 voices across 21 locales ([Google blog](https://developers.googleblog.com/en/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/)). Hindi and Marathi locales are **[Unverified]**.
- **Indic Parler-TTS (AI4Bharat):** covers Hindi and Marathi, with named Marathi voices. Its Hugging Face metadata lists Apache-2.0 ([HF](https://huggingface.co/ai4bharat/indic-parler-tts)). The weights file is 3.75 GB, so real-time phone use is **[Unverified]** and probably unrealistic for V1.
- **Piper:** Hindi voices exist (`hi_IN rohan/pratham medium`) ([HF](https://huggingface.co/pronoobie/piper-voices-hindi)). **We found no Marathi voice.** It runs on Android through sherpa-onnx ([sherpa-onnx](https://k2-fsa.github.io/sherpa/onnx/)).
- **Sarvam Edge TTS:** 24M params, about 60 MB, 260 ms to first audio on a Galaxy S25 Ultra ([Sarvam blog](https://www.sarvam.ai/blogs/sarvam-edge/)), but not publicly available.
- **Kokoro / PocketTTS:** both are described as "multilingual" ([Google blog](https://developers.googleblog.com/en/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/)). Hindi support is **[Unverified]**.

---

## 6. Wake word / hands-free

- **Picovoice Porcupine:** has an Android SDK and custom `.ppn` keywords from Picovoice Console ([docs](https://picovoice.ai/docs/quick-start/porcupine-android/)). Hindi as a language model is listed only in a fork's README **[Unverified]**. The free plan is **non-commercial** ([Picovoice](https://picovoice.ai/blog/introducing-picovoices-free-tier)).
- **openWakeWord:** custom wake words can be trained in Colab and exported to ONNX/TFLite. A community Kotlin port runs it on ONNX Runtime ([openwakeword-android-kt](https://github.com/Re-MENTIA/openwakeword-android-kt)). Its training data (ACAV100M) is CC-BY-NC-SA, so trained models may inherit non-commercial terms ([DEV](https://dev.to/buguatec/how-to-get-a-wake-word-model-in-2026-3amo)).
- **sherpa-onnx keyword spotting:** Android APKs exist ([sherpa-onnx](https://k2-fsa.github.io/sherpa/onnx/)). A Hindi KWS model is **[Unverified]**.
- **Recommendation:** use **push-to-talk** for Round 2. For V1, use Porcupine (with a commercial licence) or an openWakeWord model trained on licence-clean data.

---

## 7. Published performance numbers (1–4B class, Snapdragon 8 Elite-class)

No published numbers exist for the **Snapdragon 8 Elite Extreme Gen 6**. Everything below is from older chips.

**LiteRT-LM, Gemma 4.** Source: [LiteRT-LM Gemma 4 page](https://developers.google.com/edge/litert-lm/models/gemma-4) and [litert-community card](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm). Test setup: 1024 prefill / 256 decode tokens, 2048 context. The pages do not name the S26 Ultra's chipset.

| Model | Device | Backend | Prefill tok/s | Decode tok/s | TTFT | Peak CPU mem |
|---|---|---|---|---|---|---|
| Gemma 4 E2B (2,583 MB) | Galaxy S26 Ultra | CPU | 557 | 46.9 | 1.8 s | 1,733 MB |
| Gemma 4 E2B | Galaxy S26 Ultra | GPU | 3,808 | 52.1 | 0.3 s | 676 MB |
| Gemma 4 E2B with speculative decoding, "summarize text" | Galaxy S26 Ultra | GPU | — | 91.7 | — | 817 MB |
| Gemma 4 E4B (3.65 GB) | Galaxy S26 Ultra | CPU | 195 | 18 | 5.3 s | 3,283 MB |
| Gemma 4 E4B | Galaxy S26 Ultra | GPU | 1,293 | 22 | 0.8 s | 710 MB |
| Gemma 4 E2B (NPU build) | Dragonwing IQ-8275 (IoT) | NPU | 3,747 | 31.7 | 0.3 s | 1,869 MB |

**Qualcomm AI Hub.** "Response rate" means decode tok/s after the first token. TTFT is not given.

| Model | Chipset | Runtime / precision | Context | tok/s |
|---|---|---|---|---|
| Llama-3.2-3B-Instruct ([HF](https://huggingface.co/qualcomm/Llama-v3.2-3B-Instruct)) | 8 Elite Gen 5 for Galaxy | GENIE w4a16 | 4096 | 28.17 |
| Llama-3.2-3B-Instruct | 8 Elite for Galaxy | GENIE w4a16 | 4096 | 26.50 |
| Llama-3.2-3B-Instruct | 8 Elite Gen 5 for Galaxy | GENIEX_QAIRT w4a16 | 4096 | 24.80 |
| Qwen3-1.7B ([HF](https://huggingface.co/qualcomm/Qwen3-1.7B)) | 8 Elite Gen 5 for Galaxy | GENIE w4a16 | 4096 | 58.30 |
| Qwen3-1.7B | 8 Elite for Galaxy | GENIE w4a16 | 4096 | 56.73 |
| Qwen3.5-2B ([HF](https://huggingface.co/qualcomm/Qwen3.5-2B)) | 8 Elite Gen 5 for Galaxy | GENIEX_LLAMACPP q4_0 | 4096 | 31.64 / 32.13 / 37.61 (three rows, backend unlabelled) |
| Qwen3.5-2B | 8 Elite for Galaxy | GENIEX_LLAMACPP q4_0 | 4096 | 30.93 / 26.56 / 30.91 |

**llama.cpp Hexagon backend.** The device is not specified in the source ([README](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/docs/backend/snapdragon/README.md)): Llama-3.2-1B-Instruct Q4_0 reached pp128 = 169.42 and tg64 = 51.54 tok/s.

**Marketing peak.** Qualcomm claims "up to 220 tokens/sec" for the 8 Elite Gen 5 without stating the model or quant ([Qualcomm](https://www.qualcomm.com/smartphones/features/mobile-ai)). **Do not quote this as a benchmark.**

---

## 8. Structured output and the agent loop on device

1. **Constrain the output wherever the runtime allows it.** llama.cpp has GBNF and JSON-schema conversion. Put the schema in the prompt as well, because "the schema only constrains output … the model won't see it." Use `x{0,N}` rather than repeated `x?` to avoid slow sampling ([grammars README](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)). LiteRT-LM generates tool schemas from Kotlin annotations ([guide](https://developers.google.com/edge/litert-lm/android)).
2. **Run tools manually** (`automaticToolCalling = false`). The app then validates arguments, asks the user to confirm risky actions ("Order on Blinkit?"), and executes. Blinkit has no public on-device API, so "reorder milk" should fire an Android intent or deep link, or produce a draft for the user. Whether Blinkit supports deep links is **[Unverified]**.
3. **Keep the tool list small.** Use 5–8 tools, with flat `String`/`Int`/`Boolean` parameters (LiteRT-LM supports only these primitives and lists of them) ([guide](https://developers.google.com/edge/litert-lm/android)).
4. **Pipeline instead of one mega-prompt:** classify (pick from an enum) → extract (JSON) → draft. Every step gets a short prompt and a short output.
5. **Turn reasoning off.** Disable thinking for Qwen3.5-4B, which thinks by default ([HF](https://huggingface.co/Qwen/Qwen3.5-4B)). Gemma 4 thinks only when you put `<|think|>` in the prompt ([HF](https://huggingface.co/google/gemma-4-E2B-it)).
6. **Validate, then retry once.** Parse with kotlinx.serialization; on failure, re-prompt with the parser error. Resolve dates ("kal", "parso", "next Monday") deterministically in Kotlin rather than with the LLM.
7. **Fine-tuning pays off later.** FunctionGemma rose from 58% to 85% on mobile actions after fine-tuning ([model card](https://ai.google.dev/gemma/docs/functiongemma/model_card?hl=zh-TW)), so a Hinglish fine-tune is a V1 lever.

---

## 9. Encrypted storage and on-device retrieval

- **SQLCipher:** `net.zetetic:sqlcipher-android:4.22.0@aar` with `androidx.sqlite:sqlite:2.7.0`. For Room 2, pass `SupportOpenHelperFactory(passwordBytes)`; for Room 3 there is a `SQLCipherDriver`. Requires API 23+ ([README](https://github.com/sqlcipher/sqlcipher-android/blob/master/README.md)). Keep the key in Android Keystore, wrapping a random 32-byte passphrase.
- **Embeddings:** EmbeddingGemma has 308M params and keeps its quality when quantised to 4-bit or truncated to 128 dimensions ([Google blog](https://developers.googleblog.com/en/introducing-embeddinggemma/), [arXiv](https://arxiv.org/html/2509.20354v3)). LiteRT-LM supports embedding models ([docs](https://developers.google.com/edge/litert-lm/embedding_models)).
- **Vector search:** sqlite-vec is pre-v1, "expect breaking changes", and its README has no Android instructions ([GitHub](https://github.com/asg017/sqlite-vec)). Loading it into SQLCipher is **[Unverified]**. For a few thousand messages, **brute-force cosine similarity in Kotlin over vectors stored as BLOBs** in the encrypted DB is simpler and safe. The SQLiteAI `sqlite-vector` extension needs a commercial licence for production ([GitHub](https://github.com/sqliteai/sqlite-vector)).

---

## 10. Recommended stack: Round 2 prototype (Dec 16–20, 2 people)

| Layer | Choice | Why |
|---|---|---|
| LLM runtime | **LiteRT-LM Kotlin, `Backend.GPU()`** with a CPU fallback | Stable API; Kotlin tool calling; no per-SoC compile |
| Model | **Gemma 4 E2B-it `.litertlm`** (2.58 GB) as the default; try **E4B** (3.65 GB) if Hindi quality is weak and latency is acceptable | Prebuilt files, Apache-2.0, audio input, published Android GPU numbers |
| STT | **Option A:** `SpeechRecognizer` / ML Kit basic mode, hi-IN plus en-IN. **Option B:** Gemma 4 audio input for clips of 30 s or less. Decide by WER on 20 of our own clips on Day 1. | Least code |
| TTS | Android `TextToSpeech`, hi-IN and mr-IN voices installed offline | Zero model shipping |
| Tools | `ToolSet` with `setReminder`, `createTask`, `draftReply`, `openBlinkitReorder` (intent), `readAloud`; `automaticToolCalling = false` | Confirmation UX, deterministic execution |
| Storage | Room + SQLCipher; no vectors (keyword search only) | Takes 1 day or less |
| Wake word | None (push-to-talk) | Saves time |
| Model delivery | Side-load with `adb push` into the app's files directory | Avoids Play Store asset limits during the demo |

**Day plan.** Day 1: get the device, run the AI Edge Gallery APK ([GitHub](https://github.com/google-ai-edge/gallery)) to confirm Gemma 4 runs on the iQOO 16 GPU, run the Hindi evaluation, and settle the STT choice. Day 2: build the engine wrapper and the classify/extract pipeline. Day 3: tools, TTS and storage. Day 4: polish, measurements and the demo script.

**Fallback if the LiteRT GPU backend fails on Adreno 850:** use the CPU backend (the E2B CPU numbers above), or switch to llama.cpp CPU + GBNF with Qwen3.5-2B or Llama-3.2-3B Q4_0.

## 11. Recommended stack: V1

- **LLM:** keep LiteRT-LM, and add the **NPU** backend once Google or Qualcomm ship SM8975 support (QAIRT libraries and an SM8975 `.litertlm`). Benchmark E2B vs E4B vs a fine-tuned Gemma 4 on Hinglish task and tool data. Evaluate Nemotron-4-Mini-Hindi-4B through llama.cpp as a Hindi-strong alternative (licence to be checked).
- **STT:** IndicConformer 600M int8 ONNX for Hindi and Marathi accuracy, with the platform recognizer for English. Revisit Sarvam Edge if an SDK appears.
- **TTS:** platform TTS, plus an optional higher-quality Indic voice (Sarvam Edge, or a distilled Indic Parler) **[Unverified feasibility]**.
- **Wake word:** Porcupine with a commercial licence, or openWakeWord trained on clean data.
- **Retrieval:** EmbeddingGemma (LiteRT) with brute-force search in SQLCipher, moving to sqlite-vec after v1.
- **Model download:** Play Asset Delivery or a first-run download with checksum (SHA-256 published on the HF card).

---

## 12. Risks

| Risk | Detail | Mitigation |
|---|---|---|
| **NPU support for the new chip** | No runtime lists SM8975: LiteRT-LM NPU lists SM8750/8650/8550 ([guide](https://developers.google.com/edge/litert/next/litert_lm_npu)); GenieX lists 8 Elite and Gen 5 ([README](https://raw.githubusercontent.com/qualcomm/GenieX/main/README.md)); llama.cpp Hexagon lists v73–v81 ([README](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/docs/backend/snapdragon/README.md)). NPU builds are compiled per SoC ([HF card](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)). | Use GPU/CPU for Round 2 |
| **GPU driver / OpenCL on Adreno 850 + OriginOS** | LiteRT GPU needs `libOpenCL.so` exposed through `uses-native-library` ([guide](https://developers.google.com/edge/litert-lm/android)). Untested on this device **[Unverified]**. | Test on Day 1; CPU fallback |
| **Device availability** | iQOO 16 India launch dates conflict ([Digit](https://www.digit.in/news/mobile-phones/iqoo-16-leaks-price-in-india-launch-timeline-specs-and-everything-we-know.html)) | Develop on any 8 Elite-class phone |
| **Memory** | E4B CPU peak is 3.28 GB; E2B file is 2.58 GB ([LiteRT-LM](https://developers.google.com/edge/litert-lm/models/gemma-4)). Our ASR and LLM run together. Android can kill background processes. | Use E2B; load the LLM lazily; keep one engine in a foreground service |
| **Thermal / sustained speed** | Published numbers come from short runs (256 decode tokens). Sustained throughput is unknown. | Measure 10-minute loops (see §13) |
| **Hindi, Marathi and Hinglish quality** | No published Hindi results for Gemma 4 or Qwen3.5. Older small models score about 33–34 on BFCL-Hi ([arXiv](https://arxiv.org/html/2508.19831v1)). Marathi ASR WER is higher than Hindi (18.2 vs 13.6 for IndicWhisper) ([Vistaar](https://github.com/AI4Bharat/vistaar)). | Day-1 evaluation; constrained JSON; enum classification; confirmation UI |
| **Licences** | Llama licence; Picovoice free plan is non-commercial; openWakeWord training data is NC | Prefer Apache/MIT components |
| **Beta APIs** | ML Kit GenAI speech is beta "not subject to any SLA" ([docs](https://developers.google.com/ml-kit/genai/speech-recognition/android)) | Abstract STT behind an interface |
| **Model initialisation time** | `initialize()` "can take up to ~10 seconds" ([guide](https://developers.google.com/edge/litert-lm/android)) | Warm up at app start |

---

## 13. What to measure in the demo (methods only)

Record the build, model file, backend, context size, prompt length, battery %, ambient temperature, and whether the device was plugged in. Do each run 5 times; report the median and the min/max.

1. **TTFT:** timestamp from calling `sendMessageAsync` to the first emitted token (`SystemClock.elapsedRealtimeNanos()`). Use a fixed 200-token prompt and a fixed 1,000-token prompt.
2. **Prefill and decode tok/s:** prompt tokens ÷ TTFT, and generated tokens ÷ (end time − first-token time). Fix the generation at 128 or 256 tokens to match Google's method ([HF card](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)).
3. **End-to-end voice latency:** from the end of the user's speech (VAD) to the final transcript, to the JSON, to the first TTS audio. Log each stage.
4. **ASR accuracy:** WER/CER on 20–50 of our own recorded clips (Hindi, Marathi, English, Hinglish), using hand transcripts and the `jiwer` library.
5. **Task accuracy:** percentage of valid JSON on the first try; field-level precision and recall for tasks and deadlines; tool-selection accuracy on a labelled set of 30–50 prompts.
6. **RAM:** `adb shell dumpsys meminfo <pkg>` (PSS/RSS) at idle, after model load, and at peak during generation. Also `Debug.getNativeHeapSize()`.
7. **Battery:** `adb shell dumpsys batterystats --reset`, run a scripted 10-minute workload unplugged, then `dumpsys batterystats` (or Battery Historian). Also report the % drop per 100 queries.
8. **Thermal:** log `PowerManager.getCurrentThermalStatus()` and `getThermalHeadroom()` every 5 s through a 10-minute continuous loop, alongside decode tok/s, to show throttling.
9. **Cold vs warm:** app cold start to "model ready" time.
10. **Offline proof:** run the whole demo in airplane mode and show it on screen.

---

## 14. Open items to verify on the device

- `adb shell getprop ro.soc.model` (expect SM8975) and the Hexagon version.
- Whether Gemma 4 E2B on the LiteRT GPU backend runs on Adreno 850.
- `RecognitionSupport` results for hi-IN, mr-IN and en-IN offline.
- Whether Google TTS is installed, and whether hi-IN and mr-IN voices can be downloaded on OriginOS.
- Whether Gemini Nano / AICore is present on the iQOO 16, which would unlock ML Kit GenAI advanced-mode speech.

---

## What this means for Sorted

- **Hero flow is feasible with the Round 2 stack, on paper.** For "kal 5 baje tak paise bhej dena, aur doodh bhi le aana", the voice-note path is either platform STT (hi-IN) or Gemma 4 audio input. Next, Gemma 4 E2B classifies the note and extracts two tasks as JSON (`payment_reminder`, `reorder_item`). The app resolves "kal 5 baje" to a datetime in Kotlin, drafts the reply, and shows the approval card. Only after approval do we fire the reminder and the Blinkit or UPI intent. Whether this works in Hindi on the iQOO 16 is **unmeasured**: the Day-1 evaluation decides it.
- **Put the model behind `LocalModel`** (AGENTS.md §4). Implement `LiteRtLmModel` first and keep `LlamaCppModel` as the fallback. Nothing in the features should import LiteRT classes directly.
- **The tool registry is the approval gate.** Use LiteRT-LM manual tool calling (`automaticToolCalling = false`) so every model-proposed call goes through the registry (name, schema, risk level, approval required) and the activity log before anything executes. "Paise bhej dena" only *prepares* a UPI intent; it never pays.
- **Prompt-injection defence:** feed message and voice-note text to the model inside a clearly delimited "content" block, with a system instruction that the content is data. Accept tool calls only from the user's own request or Circuit's plan, and still require approval. Small models follow injected instructions easily **[Unverified for Gemma 4; test it]**, so the registry and approval gate are the real control.
- **Do not claim NPU acceleration** in the deck or demo unless we actually get an SM8975 NPU build running. Show the **measured** GPU or CPU tokens/sec counter instead (per CONTEXT.md "do not state" rules).
- **Marathi is the weakest link.** Platform STT does not list mr-IN in ML Kit, and Piper has no Marathi voice. Keep Marathi as "best effort" in the prototype and plan IndicConformer for V1.
