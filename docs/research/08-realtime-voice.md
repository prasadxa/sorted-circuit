# 08 — Real-time voice: speech in, speech out

Written 2026-12-16 for Sorted / Circuit. It builds on [02 §4–6](02-on-device-ai-stack.md) (offline STT, TTS and wake word) and [05](05-feature-and-build-plan.md) (Neo 6, Round 2 plan), and on decisions Q3–Q6 in `CONTEXT.md` (offline plus online modes, CallMissed behind a FastAPI relay).

**How to read this note:**
- Every factual claim links to the page it was read on. **[Unverified]** means we could not confirm it on a primary page.
- "Search snippet" means the claim came from a search result and the page itself was not read.
- Every latency number in the recommendation is a **target** (our own choice) unless it links to a vendor page. **Nothing here was measured on the Neo 6.**

---

## 0. Summary

- **Two different products hide under "voice":**
  - *Push-to-talk turns*: the user holds or taps, speaks, Circuit answers. 02 and 05 already plan this.
  - *Live conversation* (like Gemini Live or ChatGPT voice): hands-free, with endpointing, barge-in and echo cancellation.
  - Round 2 should ship the first and fake nothing about the second.
- **Two new CallMissed facts, checked today, change the online plan:**
  - **CallMissed has no standalone streaming STT socket.** Streaming STT exists only inside voice sessions and the **Managed Voice Agent** WebSocket. File STT (`saaras:v4`) accepts at most 30 s per request ([STT docs](https://docs.callmissed.com/docs/speech-to-text)).
  - **The Managed Voice Agent is a full STT→LLM→TTS socket** (`wss://api.callmissed.com/v2/voice/agent`). It has Hindi, barge-in events, per-stage `LatencyReport`, and **client-side function calls** (`FunctionCallRequest`/`FunctionCallResponse`) ([docs](https://docs.callmissed.com/docs/managed-voice-agent)). Our relay can proxy it, so the key never reaches the phone and tool execution and approvals stay on the device.
- **`bulbul:v4` is not on CallMissed.** Only `bulbul:v3` and `bulbul:v4-flash` exist, in both the TTS docs ([TTS docs](https://docs.callmissed.com/docs/text-to-speech)) and the live `/v1/models` list we queried today. `CONTEXT.md` Q4 and `ARCHITECTURE.md` say `bulbul:v4`. **Change this to `bulbul:v4-flash`, or to `bulbul:v3`, the voice-agent default.**
- **Bulbul does not stream over CallMissed REST.** `"stream": true` works only for the Deepgram Aura and Flux TTS models ([TTS docs](https://docs.callmissed.com/docs/text-to-speech)). Our current `/v1/tts` therefore returns a whole clip per request. Send it one sentence at a time.
- **Offline streaming STT in Hindi is possible but thin:**
  - Android's recognizer and ML Kit GenAI basic mode support hi-IN with partial results ([ML Kit](https://developers.google.com/ml-kit/genai/speech-recognition/android)).
  - A 28 MB int8 community streaming Zipformer for Hindi runs on sherpa-onnx ([indic-lekhan](https://huggingface.co/Henil1/indic-lekhan)).
  - Gemma 4 audio is not streaming (clips of 30 s or less, per [02](02-on-device-ai-stack.md)).
- **A third-party Play app cannot get a true always-on hotword.** `HotwordDetectionService` is a hidden system API ([AOSP](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/service/voice/HotwordDetectionService.java)). Background listening needs a `microphone` foreground service, which must be started while the app is visible ([FGS restrictions](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)). Use push-to-talk for Round 2. Make hands-free an opt-in "Live" session for launch.

---

## 1. Pipeline designs

### 1.1 Cascaded vs speech-to-speech

| Design | What it is | Pros for Sorted | Cons for Sorted |
|---|---|---|---|
| **Cascaded** (VAD → streaming STT → LLM → streaming TTS) | Separate models per stage | Works offline with our own models. The transcript is text, so the quarantine, `ApprovalGate` and activity log keep working. Each stage can be swapped (Sarvam for Indic) | Latency adds up stage by stage. Turn-taking is ours to build |
| **Speech-to-speech (S2S)** | One model hears audio and speaks audio | Lowest latency and most natural prosody. Barge-in is handled by the vendor | Online only. Hindi quality is mostly undocumented (below). Tool calls and transcripts are side channels. Costs more per minute |

**S2S options, late 2026:**
- **OpenAI Realtime.**
  - Models: `gpt-realtime-2.1` and `-mini` ([models](https://developers.openai.com/api/docs/models)).
  - Transport: WebRTC for clients, WebSocket for servers.
  - Auth: the server mints a short-lived client secret (`POST /v1/realtime/client_secrets`) because the API key must not ship in apps ([guide](https://developers.openai.com/api/docs/guides/realtime)).
  - Turn detection: `server_vad` or `semantic_vad` with `eagerness` ([VAD](https://developers.openai.com/api/docs/guides/realtime-vad)).
  - Barge-in on WebSocket: the client stops playback on `input_audio_buffer.speech_started`, then sends `conversation.item.truncate` with `audio_end_ms` ([conversations](https://developers.openai.com/api/docs/guides/realtime-conversations)).
  - Hindi is not stated on the pages read **[Unverified]**.
  - Price: $32 per 1M audio input tokens and $64 per 1M audio output tokens ([model page](https://developers.openai.com/api/docs/models/gpt-realtime-2.1)).
  - CallMissed lists both models for its voice agents ([voice agent](https://docs.callmissed.com/docs/voice-agent)).
- **Gemini Live API.**
  - Transport: stateful WebSocket. Input is 16 kHz PCM16; output is 24 kHz.
  - Language list: **hi-IN and mr-IN are listed** ([Firebase limits](https://firebase.google.com/docs/ai-logic/live-api/limits-and-specs)).
  - Session limits: about 15 min for audio-only sessions and about 10 min per connection (same page).
  - Barge-in: the server sends `interrupted: true` and discards pending function calls ([capabilities](https://aistudio.google.com/docs/live-api/capabilities)).
  - Android: a Kotlin `LiveModel` API exists in Firebase AI Logic, in Preview ([Firebase](https://firebase.google.com/docs/ai-logic/live-api)).
  - **Not on CallMissed.** Using it would break the "everything online goes through the gateway" decision.
- **xAI Grok Voice.**
  - Transport: `wss://api.x.ai/v1/realtime`, with `hi` among its languages.
  - Auth: ephemeral tokens for mobile ([docs](https://docs.grok.com/developers/model-capabilities/audio/voice-agent)).
  - Not on the CallMissed voice list.
- **CallMissed `gpt-live-1`** ("full-duplex": listens and speaks at once).
  - Tools run on a separate backend. Turn boundaries are not reported. Language is fixed per session, and Hindi is not stated.
  - Price: $0.05208/min ([full-duplex docs](https://docs.callmissed.com/docs/full-duplex-voice)).
  - Too opaque for an agent that must gate actions. Watch it.

**Our position:** stay cascaded. Our whole safety model (quarantined extractor, trusted planner, `ApprovalGate`, activity log) is built on text, and offline mode can only be cascaded. Treat S2S as a later online "premium" mode, after a Hindi bake-off.

### 1.2 Published latency budgets

- **CallMissed** targets "sub-1s from end of speech to first audio". Its stage budgets are **STT final 300 ms, LLM first token 400 ms, TTS first byte 300 ms**. It says sub-200 ms voice-to-voice "is not achievable" on this pipeline ([managed voice agent](https://docs.callmissed.com/docs/managed-voice-agent)).
- **CallMissed's live voice-model API** returned `turn_budget_ms: 1000` today and labels each model:
  - `gemma-4-31b`: p50 180 ms over 402 turns, "eligible".
  - `sarvam-105b-conversations`: p50 171 ms over 1,182 turns, "eligible".
  - `claude-haiku-5-5`, `saaras:v4`, `bulbul:v3` and `bulbul:v4-flash`: "unmeasured … not offered by default until its real latency is known".
  - Source: `GET https://api.callmissed.com/api/v1/voice/models` with our key. Our default online LLM (Haiku 5.5) therefore has **no published voice-turn latency** on the gateway.
- **Third-party guidance**, all search snippets and directional only:
  - An AWS post calls ~800 ms the point where agents feel slow ([AWS](https://builder.aws.com/content/3JDFAfXBiuwPP5MPzgf4RUWSAIp/the-800ms-rule-budgeting-latency-for-a-real-time-voice-agent-on-aws)).
  - Twilio puts VAD/endpointing at 150–400+ ms ([Twilio](https://www.twilio.com/en-us/blog/developers/best-practices/guide-core-latency-ai-voice-agents)).
  - ElevenLabs reports a P50 time-to-first-audio of ~680 ms ([ElevenLabs](https://elevenlabs.io/blog/voice-agent-latency-optimization)).

### 1.3 Turn-taking and endpointing

- **Silence-based VAD is the baseline:**
  - Gemini suggests 500–800 ms of silence works well and 100–200 ms splits utterances ([capabilities](https://aistudio.google.com/docs/live-api/capabilities)).
  - Sarvam's streaming STT defaults to `silence_duration_ms` 1000 and `prefix_padding_ms` 300 ([Sarvam realtime](https://docs.sarvam.ai/api/api-guides-tutorials/speech-to-text/realtime-streaming)).
  - CallMissed voice agents default to `min_endpointing_delay` 0.3 s (range 0.2–1.5 s). `stt_fast_endpointing` cuts end-of-speech detection from "about 320 ms" to "about 64 ms of silence" ([voice agent](https://docs.callmissed.com/docs/voice-agent)).
- **Semantic turn detectors** stop the agent cutting in when a Hindi speaker pauses mid-thought ("aur… doodh bhi"):
  - **Pipecat Smart Turn v3**: BSD-2-clause, ~8 MB int8. It takes 16 kHz audio only, up to 8 s, and **lists Hindi and Marathi** ([GitHub](https://github.com/pipecat-ai/smart-turn)). It is not documented for Android, and an ONNX/mobile port is **[Unverified]**.
  - **LiveKit turn detector**: Hindi is supported, but the text model is ~396 MB on disk under the "LiveKit Model License" ([LiveKit](https://docs.livekit.io/agents/build/turns/turn-detector/)). Too big for the phone.
  - **CallMissed** exposes `audio_turn_detector` "for English or Hindi agents" ([voice agent](https://docs.callmissed.com/docs/voice-agent)).
  - Neither detector publishes Hinglish accuracy **[Unverified]**.
- **Speculative ("eager") end-of-turn:**
  - Deepgram Flux emits `EagerEndOfTurn`/`TurnResumed`, and warns this "can increase LLM calls by 50–70%" ([Flux](https://developers.deepgram.com/docs/flux/quickstart)).
  - Use it only online. On a Snapdragon 870, a wasted local LLM prefill costs real time and heat.

### 1.4 Barge-in and echo

- **Barge-in** means stopping TTS the moment the user speaks:
  - CallMissed's socket sends `UserStartedSpeaking`, "the only barge-in signal". The client must stop playback and drop buffered audio. `min_interruption_words` defaults to 1 ([managed voice agent](https://docs.callmissed.com/docs/managed-voice-agent)).
  - Offline, our VAD must fire while TTS is playing. Then we call `TextToSpeech.stop()`, which "interrupts the current utterance … and discards other utterances in the queue" ([TTS](https://developer.android.com/reference/android/speech/tts/TextToSpeech)), and cancel LLM generation.
- **Echo** is the hard part: without AEC, the phone's own TTS triggers the VAD.
  - `MediaRecorder.AudioSource.VOICE_COMMUNICATION` "will … take advantage of echo cancellation or automatic gain control if available" ([AudioSource](https://developer.android.com/reference/android/media/MediaRecorder.AudioSource)).
  - `AcousticEchoCanceler.create(audioRecord.audioSessionId)` returns null where the device has none. Some devices insert AEC by default for some sources ([AEC](https://developer.android.com/reference/android/media/audiofx/AcousticEchoCanceler)).
  - Whether the Neo 6 has a working hardware AEC on the loudspeaker path is **unknown: Day-1 test**.
  - **Fallback if AEC is weak:** half-duplex. Mute or raise the VAD threshold while TTS plays, and offer tap-to-interrupt plus earphone-based barge-in.

---

## 2. VAD, wake word and Android hotword rules

### 2.1 VAD on Android

| Option | Licence | Facts |
|---|---|---|
| **Silero VAD** | MIT in the LICENSE file (the README badge says CC BY-NC; the LICENSE file is authoritative) ([LICENSE](https://github.com/snakers4/silero-vad/blob/master/LICENSE)) | ~2 MB; 8/16 kHz; "One audio chunk (30+ ms) takes less than 1ms to be processed on a single CPU thread" (server CPU); trained on 6,000+ languages ([README](https://github.com/snakers4/silero-vad)) |
| **gkonovalov/android-vad** | MIT | Packages WebRTC (158 KB, API 21), Silero (ONNX Runtime, API 24) and Yamnet. Silero frames at 16 kHz are 512/1024/1536 samples ([GitHub](https://github.com/gkonovalov/android-vad)) |
| **sherpa-onnx VAD** | Apache-2.0 | Silero inside sherpa-onnx. Android APKs for VAD and VAD+ASR ([GitHub](https://github.com/k2-fsa/sherpa-onnx)) |

**Pick:** Silero via android-vad for Round 2, since it is the least code. If we adopt sherpa-onnx for STT, move to its built-in VAD so there is one runtime.

### 2.2 Wake word: licences

| Engine | Licence / terms | Hindi | Notes |
|---|---|---|---|
| **Porcupine** | Repo Apache-2.0. Needs a Picovoice AccessKey ([GitHub](https://github.com/Picovoice/porcupine)) | v2.2.0 notes "Added language support for … Hindi" (same page) | A Home Assistant thread relays Picovoice saying free-tier keys stop working after **June 30, 2026**, with "no non-commercial tier planned" ([HA forum](https://community.home-assistant.io/t/fyi-picovoice-confirmed-free-tier-accesskeys-will-stop-working-after-june-30-2026/1012744)). Not an official page, so **[Unverified]**. Assume a paid licence |
| **openWakeWord** | Code Apache-2.0. **Pretrained models CC BY-NC-SA 4.0** ([GitHub](https://github.com/dscripka/openWakeWord)) | "Currently … only supports English" (same page) | Training data is synthetic TTS. A custom "Circuit" model would still need licence-clean negatives ([02 §6](02-on-device-ai-stack.md)) |
| **microWakeWord** | No licence stated in the README ([GitHub](https://github.com/kahrendt/microWakeWord)) | — | Targets TFLite Micro on microcontrollers. Not a fit |
| **sherpa-onnx KWS** | Apache-2.0 runtime. Open-vocabulary keywords via `text2token` | Models only for zh/en ([KWS models](https://k2-fsa.github.io/sherpa/onnx/kws/pretrained_models/index.html)) | An English-phoneme "Circuit" keyword may work **[Unverified]** |

### 2.3 Android rules for "always listening"

- **System hotword APIs are closed:**
  - `HotwordDetectionService` is `@SystemApi`/`@hide` ([AOSP](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/service/voice/HotwordDetectionService.java)).
  - The audio-sharing doc treats the Assistant as privileged because it is "pre-installed and holds `ROLE_ASSISTANT`" ([sharing audio input](https://developer.android.com/media/platform/sharing-audio-input)).
  - Apps can request `ROLE_ASSISTANT` through `RoleManager` with user consent ([RoleManager](https://developer.android.com/reference/android/app/role/RoleManager)). Whether a Play-installed app gets useful hotword privileges that way is **[Unverified]**. The AOSP sample says to install into the system partition ([sample](https://android.googlesource.com/platform/development/+/92982c184d/samples/VoiceInteractionService/)).
  - This is the **OEM route** that 05 mentions (Circuit shipped inside OriginOS), not a Play route.
- **What a Play app can do:** run a `microphone` foreground service.
  - It needs `FOREGROUND_SERVICE_MICROPHONE` and `RECORD_AUDIO` ([FGS types](https://developer.android.com/develop/background-work/services/fgs/service-types)).
  - It cannot be started from the background on API 34+ (`SecurityException`), except via notification or widget interaction and other listed exemptions ([restrictions](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)).
  - Play's declaration covers "voice commands for a virtual assistant without saving", and requires a video and a clear ongoing notification ([Play policy](https://support.google.com/googleplay/android-developer/answer/13392821)).
- **Privacy indicators:**
  - Android 12+ shows a mic icon and a Privacy Dashboard timeline.
  - The Quick Settings mic toggle makes apps receive silent audio. Detect it with `SensorPrivacyManager.supportsSensorToggle(MICROPHONE)` ([explaining access](https://developer.android.com/training/permissions/explaining-access)).
  - Without an FGS or visible UI, capture "received silence" from Android 9 on ([sharing audio input](https://developer.android.com/media/platform/sharing-audio-input)).
- **Battery:** `SpeechRecognizer` "is not intended to be used for continuous recognition, which would consume a significant amount of battery" ([SpeechRecognizer](https://developer.android.com/reference/android/speech/SpeechRecognizer)). Always-on listening therefore means our own low-power VAD/KWS loop, not the recognizer.

---

## 3. Streaming STT

### 3.1 Offline: what streams partials in Hindi or Hinglish

| Engine | Streaming? | Hindi / Hinglish | Size / licence | Notes |
|---|---|---|---|---|
| **Android `SpeechRecognizer`** (on-device) | Partials via `EXTRA_PARTIAL_RESULTS`, but "the server may ignore" the request ([RecognizerIntent](https://developer.android.com/reference/android/speech/RecognizerIntent)) | hi-IN offline depends on the installed engine; one anecdotal Hinglish test ([02 §4](02-on-device-ai-stack.md)) | System | Must run on the main thread. Silence extras "may have no effect" (same page). Takes our own audio via `EXTRA_AUDIO_SOURCE` (a `ParcelFileDescriptor`, default 16 kHz mono PCM16), so it can share one mic pipeline with our VAD (same page) |
| **ML Kit GenAI speech recognition** (beta) | Streaming with partials | Basic mode hi-IN (beta), API 31+. Advanced mode needs a Gemini Nano device ([ML Kit](https://developers.google.com/ml-kit/genai/speech-recognition/android)) | AICore download | Neo 6 basic-mode availability **[Unverified]**. Beta, with no SLA |
| **sherpa-onnx + indic-lekhan** | True streaming Zipformer transducer, 320/640 ms chunks | hi/ta/te/ur, each with a per-language joiner that restricts output to that script. Hindi WER/CER 15.4/6.9 (int8, 640 ms, 100 dev clips, *not* a test set) | 28 MB int8; **CC BY 4.0** ([HF](https://huggingface.co/Henil1/indic-lekhan)) | Community model with a single author. English words in Hinglish will come out in Devanagari (inference from the script-restricted joiner) **[test]**. sherpa-onnx itself is Apache-2.0 with a Kotlin API ([GitHub](https://github.com/k2-fsa/sherpa-onnx)) |
| **Vosk small-hi 0.22** | Vosk is a streaming recognizer; partials not confirmed on the models page **[Unverified]** | Hindi | 42 MB, Apache-2.0. WER 20.89 (IITM) / 24.72 (MUCS) ([Vosk models](https://alphacephei.com/vosk/models)) | Older; a fallback |
| **Gemma 4 E2B audio** | No: clips of 30 s or less, after endpointing | Hindi **[Unverified]** ([02](02-on-device-ai-stack.md)) | Already loaded as our LLM | Good for "transcribe + understand" in one pass, but the user sees no live captions |
| **IndicConformer 600M** | No streaming variant found ([HF](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual)) | 22 languages incl. Marathi | MIT; large | Use for batch voice notes (the V1 plan in 02), not live captions. A 120M Hindi variant exists ([HF](https://huggingface.co/ai4bharat/indicconformer_stt_hi_hybrid_ctc_rnnt_large), search snippet) |
| **Whisper / whisper.cpp** | Not real streaming: the maintainer says it "doesn't support real-time per se" ([discussion](https://github.com/openai/whisper/discussions/2)) | — | MIT | Skip for live use |
| **Moonshine** | Streaming | STT list has **no Hindi** ([GitHub](https://github.com/moonshine-ai/moonshine)) | MIT | Skip |

**Marathi offline live STT:** nothing streaming was found. Use the push-to-talk batch path (platform recognizer if mr-IN exists, else IndicConformer later).

### 3.2 Online streaming options

| Path | Streaming facts | Fit |
|---|---|---|
| **CallMissed file STT** `POST /v1/audio/transcriptions` | Not streaming. `saaras:v4` accepts ≤30 s. Modes include `codemix` and `translit` ([docs](https://docs.callmissed.com/docs/speech-to-text)) | Push-to-talk turns: endpoint on the phone, then upload one utterance |
| **CallMissed Managed Voice Agent** | Streaming STT inside a full agent session. Binary `linear16` 8–48 kHz; 20–100 ms frames ([docs](https://docs.callmissed.com/docs/managed-voice-agent)) | Live conversation (online) |
| Sarvam direct (`wss://api.sarvam.ai/speech-to-text/ws`) | `saaras:v4`, `codemix` mode, `vad_signals`, `flush` ([Sarvam WS](https://docs.sarvam.ai/api-reference-docs/speech-to-text/transcribe/ws)). `codemix` applies to final transcripts only ([guide](https://docs.sarvam.ai/api/api-guides-tutorials/speech-to-text/realtime-streaming)) | Not via the gateway, so it breaks the gateway-only decision |
| Deepgram Flux multi | Turn events; `hi` is listed, `mr` is not ([Flux](https://developers.deepgram.com/docs/flux/quickstart)); streaming-only on CallMissed ([docs](https://docs.callmissed.com/docs/speech-to-text)) | Inside voice sessions only |
| OpenAI realtime transcription | `gpt-live-transcribe` needs client-side VAD and `input_audio_buffer.commit` ([guide](https://developers.openai.com/api/docs/guides/realtime-transcription)). `gpt-4o-transcribe` file streaming is deprecated, shutting down 2027-02-26 ([STT guide](https://developers.openai.com/api/docs/guides/speech-to-text)) | Not exposed by CallMissed as a raw socket |

**Proxying through FastAPI:**
- FastAPI WebSockets carry binary and text. Reject auth with `WebSocketException(WS_1008_POLICY_VIOLATION)` ([FastAPI](https://fastapi.tiangolo.com/advanced/websockets/)).
- The upstream client is `websockets.asyncio.client.connect(url, additional_headers=…)` ([websockets](https://websockets.readthedocs.io/en/stable/reference/asyncio/client.html)).
- The CallMissed socket accepts `Authorization: Token|Bearer cm_…` ([docs](https://docs.callmissed.com/docs/managed-voice-agent)). The relay adds the header upstream. The phone authenticates to the relay with its device token; OkHttp can set headers on Android.
- Vendors are explicit that API keys must not be shipped in apps ([OpenAI auth](https://developers.openai.com/api/docs/api-reference/authentication)).

**Cost (published):**
- Per hour: `saaras:v4` file $0.3125/hr, `deepgram-nova-3` streaming $0.4792/hr (from CallMissed `/v1/models`, queried today).
- Managed voice sessions add a platform fee of ₹1/min ([docs](https://docs.callmissed.com/docs/managed-voice-agent)).

---

## 4. Streaming TTS

### 4.1 Online

- **CallMissed `/v1/audio/speech`:**
  - Models: `bulbul:v3` (default, 37 voices, 11 languages) and `bulbul:v4-flash` (222 personas, 9 languages plus Hinglish). Both list hi-IN and mr-IN. Max 2,500 characters.
  - Formats: `pcm`/`wav`/`opus`/`mp3` and others. Headerless `pcm` defaults to 8000 Hz, so set `speech_sample_rate` ([TTS docs](https://docs.callmissed.com/docs/text-to-speech)).
  - **`stream: true` only for Deepgram Aura/Flux TTS.** Bulbul responses are buffered (same page).
- **Voices from today's `/api/v1/voice/models` response:**
  - `bulbul:v4-flash` Hindi personas such as `kavya_hi_conversational` and `rahul_hi_conversational`.
  - Nine Marathi personas, e.g. `ishita_mr_conversational`, `nilesh_mr_conversation`.
- **Within voice sessions:**
  - `microsoft-neural-tts` (57 voices, 12 Indian languages, "processed in India") streams.
  - `mai-voice-2.1-flash` streams and is preview-only, with Hindi but no Marathi listed (CallMissed `/v1/models`).
  - Azure's catalogue has `mr-IN-AarohiNeural` and `mr-IN-ManoharNeural` ([Azure](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=tts)).
- **gpt-4o-mini-tts** is deprecated, shutting down **2027-01-06** ([OpenAI TTS](https://developers.openai.com/api/docs/guides/text-to-speech)). Do not build on it.
- **Sarvam direct TTS WebSocket** (`config` → text → `flush`, opus/linear16 output) exists ([Sarvam TTS WS](https://docs.sarvam.ai/api-reference-docs/text-to-speech/stream.md)). The gateway does not expose it.

### 4.2 Offline

- **Android `TextToSpeech`** with hi-IN or mr-IN voices installed ([02 §5](02-on-device-ai-stack.md)).
  - Check `Voice.isNetworkConnectionRequired()` and `getLatency()` (`LATENCY_VERY_LOW` is about 20 ms or less) ([Voice](https://developer.android.com/reference/android/speech/tts/Voice)).
  - Queue sentences with `QUEUE_ADD` and track playback with `UtteranceProgressListener` (`onStart`, `onDone`, `onRangeStart` if the engine gives timings) ([listener](https://developer.android.com/reference/android/speech/tts/UtteranceProgressListener)).
  - Whether OriginOS ships Google TTS with an offline Hindi voice is **[Unverified]**.
- **Piper `hi_IN rohan` medium** via sherpa-onnx ([piper-voices](https://huggingface.co/rhasspy/piper-voices/tree/main/hi)). No Marathi.
- **Kokoro-82M**, Apache-2.0: four Hindi voices, each graded "C" by the author ([VOICES.md](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md)).
- **Avoid:**
  - `facebook/mms-tts-hin`: CC-BY-NC ([HF](https://huggingface.co/facebook/mms-tts-hin)).
  - Indic Parler-TTS: 0.9B, too heavy for real time on an SD870 (inference) ([HF](https://huggingface.co/ai4bharat/indic-parler-tts)).

### 4.3 Sentence-chunked streaming (both modes)

**Goal:** speak sentence 1 while the LLM is still writing sentence 2.

1. **Chunker.** Buffer LLM tokens. Flush at `।`, `.`, `?`, `!`, or a newline. Also flush at a comma once the buffer reaches about 60 characters, and force a flush at about 150 characters. These are our choices; Sarvam's own `max_chunk_length` defaults to 150 ([Sarvam TTS WS](https://docs.sarvam.ai/api-reference-docs/text-to-speech/stream.md)).
2. **First chunk short.** Let the first flush happen earlier, about 40 characters, to cut time-to-first-audio.
3. **Offline:** each chunk becomes one `speak(…, QUEUE_ADD, utteranceId)`.
4. **Online:** each chunk becomes one relay `/v1/tts` call, pipelined (request chunk 2 while chunk 1 plays) and played through one `AudioTrack`. Request `pcm` at an explicit rate.
5. **Normalise before TTS.** Turn ₹ amounts, phone numbers and times into words in the reply language. Android `TtsSpan.TYPE_MONEY`/`TYPE_TELEPHONE` hints exist, but engines only "may" use them ([TtsSpan](https://developer.android.com/reference/android/text/style/TtsSpan)). CallMissed notes that Hindi numbers are read in Devanagari ([voice agent](https://docs.callmissed.com/docs/voice-agent)).
6. **Cache.** Key fixed phrases ("Haan ji", "Ek second…", confirmation templates, error lines) by (engine, voice, text). Synthesize them once and store PCM on disk. This is cheap, and it hides LLM latency with an instant acknowledgement earcon or phrase.

---

## 5. Voice UX for an agent that acts

- **Confirmations follow risk.** Google's conversation-design guidance says explicit confirmation of actions is rare and fits steps that are hard to undo, "such as … completing a transaction". Implicit confirmation of parameters is the common case, and users should be able to correct in one step ("no, 7 AM") ([Google](https://developers.google.com/assistant/conversation-design/confirmations)). Mapped to our `ApprovalGate` risk levels:
  - **LOW** (reminder, open app): implicit. "Theek hai, kal 5 baje yaad dila dungi."
  - **MEDIUM** (send WhatsApp reply, open a Blinkit draft): explicit by voice or tap. "Rahul ko 'main 10 min mein aata hoon' bhejun? Haan bolo ya tap karo."
  - **HIGH** (UPI payment, placing an order): **voice can preview, only a tap approves.** "₹45, Amul Taaza 1 litre, Blinkit se. Confirm karne ke liye button dabao." The UPI PIN is still typed in the UPI app.
  - **Why HIGH needs a tap:** ASR false accepts ("haan" vs "na") and TTS echo can produce a fake yes, and spoken confirmation is hard to audit.
  - **Precedent:** NPCI's Hello! UPI does voice payments in Hindi and English ([NPCI](https://npci.org.in/what-we-do/hello-upi/product-overview)), still behind the UPI PIN.
- **Read back the facts that matter.** Speak the amount in words, the payee name, and the last 4 digits of the number or UPI ID. Show the same on the card. Never read OTPs or PINs (05 rule).
- **Multilingual switching:**
  - Detect the language per turn: Sarvam `language_code` `unknown` auto-detects ([Sarvam WS](https://docs.sarvam.ai/api-reference-docs/speech-to-text/transcribe/ws)). Offline, use the user's preference plus the script of the transcript.
  - Reply in the user's language and voice. Switch the TTS voice when the reply language changes. Bulbul voice names are per model and per language ([Sarvam TTS WS](https://docs.sarvam.ai/api-reference-docs/text-to-speech/stream.md)).
  - **Language is fixed at session start** on CallMissed `gpt-live-1` ([docs](https://docs.callmissed.com/docs/full-duplex-voice)). On the managed agent, change it with `UpdateListen`/`UpdateSpeak` ([docs](https://docs.callmissed.com/docs/managed-voice-agent)); how smoothly that works mid-session is **[Unverified]**.
- **Push-to-talk vs hands-free:**
  - **Push-to-talk** (hold or tap) is the default. It works offline, needs no FGS, and avoids echo.
  - **"Live" mode** is an explicit session the user starts from a visible screen or notification (FGS rules, §2.3). It shows a persistent "Listening · Online/Offline" banner and ends after N seconds of silence.
- **Accessibility and privacy:**
  - Always show live captions and the reply text. Voice is never the only channel.
  - Respect TalkBack: do not speak over it; pause our TTS when accessibility speech is active **[Unverified API detail]**.
  - Show our own listening indicator in addition to the system mic dot.
  - The Online badge applies to voice as well. The activity log records "audio streamed to CallMissed via relay: N s".

---

## 6. Android audio engineering

- **Capture format:**
  - Request 16 kHz mono PCM16 (what Silero, sherpa-onnx, Smart Turn and Sarvam want). Only 44.1 kHz is guaranteed on all devices ([AudioRecord](https://developer.android.com/reference/android/media/AudioRecord)), so fall back to 48 kHz and resample in code.
  - Make buffers ≥ `getMinBufferSize()`.
  - Read in 20–32 ms frames (512 samples = 32 ms fits Silero).
- **Source:**
  - Use `VOICE_COMMUNICATION` in Live mode, for AEC, NS and AGC where available.
  - Use `VOICE_RECOGNITION` for push-to-talk with no playback.
  - Attach `AcousticEchoCanceler` to the record's session ID if `isAvailable()` ([AEC](https://developer.android.com/reference/android/media/audiofx/AcousticEchoCanceler)).
  - Register an `AudioRecordingCallback` to detect being silenced by a higher-priority app ([sharing audio input](https://developer.android.com/media/platform/sharing-audio-input)).
- **One mic owner.** Two ordinary apps can never capture at once (Android 10+), and privacy-sensitive sources win (same page). Inside our app, run one `AudioRecord` → ring buffer → VAD → STT engine. If we use `SpeechRecognizer`, feed it through `EXTRA_AUDIO_SOURCE` instead of letting it open the mic ([RecognizerIntent](https://developer.android.com/reference/android/speech/RecognizerIntent)).
- **Oboe.** Apache-2.0 C++ ([GitHub](https://github.com/google/oboe)). Its default input preset is VoiceRecognition, and its tuning advice targets games and synths ([FullGuide](https://raw.githubusercontent.com/google/oboe/main/docs/FullGuide.md)). **Not needed:** Kotlin `AudioRecord`/`AudioTrack` is enough at our latency scale, and the team has no NDK experience.
- **Audio focus:**
  - Request `AUDIOFOCUS_GAIN_TRANSIENT` with `CONTENT_TYPE_SPEECH` while Circuit speaks, so music ducks or pauses.
  - **Targeting API 35+, focus requests fail unless we are the top app or run an FGS** ([audio focus](https://developer.android.com/media/optimize/audio-focus)).
- **Bluetooth headsets.** Use `setCommunicationDevice()` from `availableCommunicationDevices` (needed for BLE Audio). The change callback can take up to 30 s. Call `clearCommunicationDevice()` at the end of the session. `startBluetoothSco` is deprecated ([BLE audio](https://developer.android.com/develop/connectivity/bluetooth/ble-audio/audio-manager)). Headsets also fix most echo problems.
- **Background and battery:**
  - The mic FGS rules are in §2.3.
  - Doze suspends network and wakelocks for idle apps ([Doze](https://developer.android.com/training/monitoring-device-state/doze-standby)).
  - Keep the LLM and STT unloaded until VAD fires (05 risk 9). In Live mode only VAD runs continuously. vivo/OriginOS background killing is **[Unverified]** and on 05's Day-1 list.

---

## 7. Recommended voice architecture for Sorted (what this means for Sorted)

### 7.1 Shape

One `VoiceSession` state machine in the app: `IDLE → LISTENING → ENDPOINTING → THINKING → SPEAKING → (barge-in → LISTENING)`. It drives two interchangeable back-ends behind the existing `SpeechToText`/`TextToSpeech` interfaces, plus a new `LiveVoiceClient` for the online socket.

**Offline pipeline (default, airplane mode):**
`AudioRecord 16 kHz` → **Silero VAD** → STT → **`LocalModel`** (Gemma 4 E2B or Qwen fallback, streaming tokens) → sentence chunker → **Android TTS** (`QUEUE_ADD`) → `ApprovalGate` card for any action.

The STT stage is chosen by the Day-1 bake-off:
- platform recognizer with partials,
- sherpa-onnx streaming Hindi with partials, or
- Gemma 4 audio on the endpointed clip.

**Online pipeline:**
- **(a) Push-to-talk turns, Round 2.** This reuses the existing relay endpoints: on-device VAD endpoint → `/v1/stt` (`saaras:v4`, `mode=codemix`, ≤30 s) → `/v1/chat` SSE → chunker → `/v1/tts` per sentence (`bulbul:v4-flash`).
- **(b) Live conversation, launch.**
  - Path: the phone streams PCM to **relay `wss://…/v1/voice/live`**, and the relay proxies to **CallMissed Managed Voice Agent**: `saaras:v4` STT, LLM, `bulbul` TTS, barge-in.
  - **Tools are client-side:** each `FunctionCallRequest` goes to the phone's `ToolRegistry` and then the `ApprovalGate`, and the app returns a `FunctionCallResponse`.
  - **Safety rule:** the live agent is the *trusted planner for the user's own speech only*. Untrusted content (messages, voice notes) reaches it only as extractor output (summaries/JSON), never raw. The relay strips any `endpoint` from tools.

### 7.2 Round 2 (Dec 16–20) vs launch

| Layer | Round 2 | Launch (Play) |
|---|---|---|
| Interaction | Push-to-talk; tap to stop TTS | Push-to-talk plus opt-in Live mode (FGS `microphone` with notification); wake word only inside Live mode |
| Duplex / barge-in | Half-duplex: mic closed while speaking; tap interrupts | Full-duplex barge-in when AEC is verified on the device or a headset is connected; otherwise half-duplex |
| VAD / endpointing | Silero (android-vad), fixed silence (target 600 ms) | Silero plus Smart Turn v3 on-device if an ONNX port runs fast enough on SD870 **[Unverified]**; Hindi pause tuning from real data |
| Offline STT | Day-1 bake-off (02/05): platform recognizer vs Gemma audio | sherpa-onnx streaming Hindi (indic-lekhan or our own fine-tune) for live captions; IndicConformer for batch hi/mr |
| Offline TTS | Android TTS hi-IN/mr-IN, sentence-chunked | Same, plus Piper/Kokoro Hindi as a selectable voice; phrase cache |
| Online | Cascaded through existing `/v1/stt`, `/v1/chat`, `/v1/tts`; `bulbul:v4-flash` | `/v1/voice/live` proxy to the Managed Voice Agent; evaluate `gpt-realtime-2.1` S2S on Hindi as a premium mode |
| Wake word | None | Porcupine (paid) or a custom "Circuit" model on licence-clean data; never always-on outside an FGS session |

### 7.3 Turn sequence and latency budget (targets, not measurements)

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant A as App (VoiceSession)
  participant V as Silero VAD (on-device)
  participant S as STT (offline engine / relay→CallMissed)
  participant L as LLM (LocalModel / relay→CallMissed)
  participant T as TTS (Android TTS / bulbul)
  participant G as ApprovalGate
  U->>A: speaks ("Amul Taaza 1 litre mangwa do")
  A->>V: 32 ms PCM frames (continuous)
  V-->>A: speech end + hangover — TARGET 500–600 ms offline · 300 ms online (CallMissed default)
  A->>S: finalize utterance (partials already on screen)
  S-->>A: final transcript — TARGET ≤300 ms after endpoint (CallMissed stage budget 300 ms)
  A->>L: prompt + transcript (stream)
  L-->>A: first sentence — TARGET online ≤400 ms TTFT (CallMissed budget) · offline TTFT = MEASURE on Neo 6
  A->>T: sentence 1 (chunker)
  T-->>U: first audio — TARGET ≤300 ms after sentence 1 (CallMissed budget) · cached "Ek second…" ≤100 ms if LLM is slow
  L-->>A: tool proposal reorder_item(args)
  A->>G: approval card (MEDIUM/HIGH)
  T-->>U: "₹xx, Amul Taaza 1 L, Blinkit — confirm karne ke liye tap karo"
  U->>G: tap approve
  Note over U,T: Barge-in: VAD speech-start during SPEAKING → TTS.stop() + cancel LLM — TARGET ≤200 ms to silence
  Note over A: End-of-speech → first audio TARGET: online ≤1.2 s (vendor goal sub-1 s) · offline ≤2.5 s — all unmeasured
```

The online targets borrow CallMissed's published stage budgets ([docs](https://docs.callmissed.com/docs/managed-voice-agent)), plus a relay hop we have not measured. The offline total is our own target and depends entirely on Neo 6 LLM speed, which [05 §0](05-feature-and-build-plan.md) says is unknown. `TimingRecorder` should log each stage, and the online path should also log CallMissed's `LatencyReport` (`eou_latency`, `stt_latency`, `ttt_latency`, `tts_latency`, `total_latency`).

### 7.4 Relay WebSocket API sketch (`/v1/voice/live`, launch; optional stretch in Round 2)

```text
Connect:  wss://relay.example/v1/voice/live
          Header: Authorization: Bearer <device token>   (OkHttp sets headers; V1 → short-lived signed token, see ARCHITECTURE §5)
          Relay → upstream: wss://api.callmissed.com/v2/voice/agent  with  Authorization: Token <CALLMISSED_API_KEY>

Client → relay (text JSON, first frame within 10 s):
  {"type":"start","feature":"live_chat","lang":"hi-IN","voice":"kavya_hi_conversational",
   "prompt":"<app prompt file>","tools":[{name,description,parameters}...],
   "audio":{"in":{"encoding":"linear16","sample_rate":16000},"out":{"encoding":"linear16","sample_rate":24000}}}
Relay builds upstream Settings itself:
  - agent.stt.model / llm.model / tts.model from server allow-list (client cannot choose)
  - tools: name/schema allow-list; strips any "endpoint" (forces client_side)
  - agent.max_duration_seconds cap (e.g. 600), allow_interruptions=true, min_interruption_words=1
Client → relay (binary): PCM16 frames, 20–100 ms each (≤5 s or upstream drops it)
Client → relay (text): {"type":"tool_result","id","name","content"}   → FunctionCallResponse
                       {"type":"context","id","text"}                 → UpdateContext (extractor summaries only)
                       {"type":"keepalive"} | {"type":"end"}
Relay → client (binary): agent PCM16 audio
Relay → client (text, renamed pass-through of upstream events):
  user_speaking (UserStartedSpeaking → client stops playback, drops buffer)
  transcript {role, content}        (ConversationText)
  agent_thinking | agent_speaking {total_latency, tts_latency, ttt_latency} | agent_audio_done
  tool_call {id, name, arguments}   (FunctionCallRequest; client runs registry + ApprovalGate)
  tool_cancelled {id}               (FunctionCallCancelled)
  latency {eou, stt, ttt, tts, total}   (LatencyReport)
  error {code, message}             (never echoes content)
Relay rules: drop client UpdatePrompt/UpdateThink/InjectAgentMessage; per-token concurrent-session limit (1);
  log only bytes, seconds, model ids, latency events; close both sides on either close; 2-min idle (upstream rule).
```

Round 2 keeps the existing REST endpoints. Change `TTS_MODEL` to `bulbul:v4-flash` (or `bulbul:v3`), and have `/v1/tts` request `response_format=pcm` with an explicit `speech_sample_rate`.

### 7.5 Open questions

1. **Neo 6 AEC:** does `VOICE_COMMUNICATION` + `AcousticEchoCanceler` stop loudspeaker TTS from triggering VAD? This decides full-duplex vs half-duplex on stage.
2. **Offline STT winner** for live captions: platform recognizer partials on OriginOS vs sherpa-onnx indic-lekhan vs Gemma audio. Measure WER on our 20 clips, plus partial-latency and Hinglish script behaviour.
3. **Offline LLM TTFT** on the SD870 (05 §0). It sets the whole offline budget and decides whether we need a "thinking" earcon or phrase.
4. **CallMissed latency** for `claude-haiku-5-5`, `saaras:v4` and `bulbul:v4-flash` in voice sessions: all "unmeasured" today. Should Live mode use `sarvam-105b-conversations` or `gemma-4-31b` (measured p50s 171 ms and 180 ms) for speed, and leave Haiku to the planner?
5. **Can the Managed Voice Agent run STT-only?** The docs don't say. If not, push-to-talk dictation can't stream online, and captions arrive only at the end.
6. **Is Hinglish handled** by `saaras:v4` `codemix` in the voice-agent session (the docs say codemix is final-only on Sarvam's own socket)? What script do we want in transcripts: Devanagari, Latin or mixed?
7. **Marathi live:** no streaming offline STT exists. Online it is available via `saaras:v4` and `bulbul` mr-IN. Is "Marathi = online-only live, offline push-to-talk" acceptable?
8. **Wake word licence:** confirm Picovoice's current terms on its official pricing page, or budget for training a custom model.
9. **Data handling:** `zero_data_retention` is `false` for `saaras:v4` and `bulbul` in `/v1/models` (both "processing: india"). Does voice-session audio retention ([voice data retention](https://docs.callmissed.com/docs/voice-data-retention), not read) need a consent line in onboarding?
10. **Gemini Live** lists hi-IN and mr-IN, but it is not on the gateway. Do we ever allow a second vendor for a premium voice mode?
