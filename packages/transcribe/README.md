# @clipy/transcribe

**Turn audio and video recordings into timestamped text with local or cloud-based speech transcription.**

`@clipy/transcribe` is a package for converting speech from audio and video recordings into text. It provides multiple transcription options, including local speech models and online transcription services.

You can choose to process audio locally on your computer or send it to an online provider using your own API key.

## Table of Contents

- [Features](#features)
- [Supported Transcription Options](#supported-transcription-options)
- [Audio Privacy](#audio-privacy)
- [Local Speech Models](#local-speech-models)
- [Downloading and Checking Models](#downloading-and-checking-models)
- [Getting Started](#getting-started)
- [Using Local Transcription](#using-local-transcription)
- [Transcription Options](#transcription-options)
- [Understanding the Result](#understanding-the-result)
- [Understanding Transcript Gaps](#understanding-transcript-gaps)
- [Other Exports](#other-exports)
- [Error Classes](#error-classes)
- [Requirements](#requirements)
- [FFmpeg Setup](#ffmpeg-setup)
- [Development](#development)

## Features

- **Local transcription:** Process speech on your computer without sending audio to an online transcription provider.
- **Online transcription:** Connect to services such as Deepgram, AssemblyAI, Gemini, and others.
- **Timestamp support:** Get start and end times for each transcript segment.
- **Speaker detection:** Get speaker labels from supported providers.
- **Audio track selection:** Select an individual audio track or mix all tracks together.
- **Progress updates:** Track transcription progress.
- **Cancellation support:** Stop an ongoing transcription when needed.

## Supported Transcription Options

Choose a transcription provider using the `kind` property in the configuration.

| Option | Description |
|---|---|
| `none` | Skips transcription. |
| `local` | Uses a speech model installed on your computer. |
| `openai-compatible` | Uses an OpenAI-compatible API. |
| `deepgram` | Uses Deepgram for transcription. |
| `assemblyai` | Uses AssemblyAI. |
| `elevenlabs` | Uses ElevenLabs. |
| `gemini` | Uses Gemini. |
| `revai` | Uses Rev AI. |

Online providers require your own API key. When an online provider is selected, audio is sent to that provider for processing.

## Audio Privacy

Audio processing depends on the transcription option you select.

| Transcription option | Where audio is processed |
|---|---|
| `none` | No transcription is performed. |
| `local` | Audio is processed on your computer. |
| `openai-compatible` | Audio is sent to the selected API provider. |
| `deepgram` | Audio is sent to Deepgram. |
| `assemblyai` | Audio is sent to AssemblyAI. |
| `elevenlabs` | Audio is sent to ElevenLabs. |
| `gemini` | Audio is sent to Gemini. |
| `revai` | Audio is sent to Rev AI. |

**Privacy note:** Local transcription keeps audio processing on your device. Online transcription sends audio to the selected service. You must provide your own API key for online providers.

The package does not log API keys, response bodies, or transcript text.

## Local Speech Models

The package provides two models for local transcription.

| Model | Description | Approximate download size |
|---|---|---:|
| `english-fast` | Parakeet model for English speech. | 104 MB |
| `multilingual` | Whisper model for multiple languages. | 161 MB |

Models are **not downloaded automatically**. The application or CLI should ask the user for permission before downloading a model.

## Downloading and Checking Models

Use `modelStatus()` to check whether a model is installed and `downloadModel()` to download it when needed.

```ts
import { downloadModel, modelStatus } from "@clipy/transcribe";

// Check whether the English model is installed.
const englishStatus = modelStatus("english-fast");

console.log(englishStatus.installed);
console.log(englishStatus.dir);

// Download the model if it is not installed.
if (!englishStatus.installed) {
  await downloadModel("english-fast");
}

// Check whether the multilingual model is installed.
const multilingualStatus = modelStatus("multilingual");

console.log(multilingualStatus.installed);

// Download it if needed.
if (!multilingualStatus.installed) {
  await downloadModel("multilingual");
}
```

### Model management functions

- `modelStatus()` returns:
  - `installed`: Whether the model is installed and its required files are present.
  - `dir`: The folder where the model is stored.
- `downloadModel()` downloads the selected model and returns its folder after a successful download.

Model downloads also support progress updates and cancellation.

**Download verification:** Downloaded model files are checked using SHA-256 checksums.

## Getting Started

Import `transcribe()` to process a recording.

### Skip transcription

Use `kind: "none"` when you do not want to perform transcription.

```ts
import { transcribe } from "@clipy/transcribe";

const result = await transcribe(
  "recording.mp4",
  { kind: "none" }
);

console.log(result);
```

### Transcribe using an online provider

For example, you can use Deepgram by providing your API key.

```ts
import { transcribe } from "@clipy/transcribe";

const result = await transcribe(
  "recording.mp4",
  {
    kind: "deepgram",
    apiKey: process.env.DEEPGRAM_API_KEY!,
  }
);

console.log(result.segments);
```

Remember that online transcription sends audio to the selected provider.

## Using Local Transcription

You can also transcribe recordings without sending audio to an online service.

First, download the required model. Then select it using `kind: "local"`.

```ts
import { downloadModel, transcribe } from "@clipy/transcribe";

// Download the English model.
await downloadModel("english-fast");

// Transcribe the recording locally.
const result = await transcribe(
  "recording.mp4",
  {
    kind: "local",
    model: "english-fast",
  }
);

console.log(result.segments);
```

The selected model must be downloaded before local transcription can be used.

Downloaded model files are verified using SHA-256 checksums.

## Transcription Options

You can pass additional options to control how transcription works.

| Option | Description |
|---|---|
| `signal` | Stops transcription when needed. |
| `modelDir` | Sets the folder where models are stored. |
| `onProgress` | Receives transcription progress updates. |
| `audioTrack` | Selects an audio track or uses `"mix"` for all tracks. |
| `threads` | Sets the number of CPU threads used by the local model. |
| `speechEngine` | Sets the path to the local speech engine. |
| `diarize` | Requests speaker labels from supported services. |

**Speaker detection:** Speaker labels are currently supported only by Deepgram and AssemblyAI.

## Understanding the Result

The `transcribe()` function returns a result containing transcript segments, the engine used, the language (when available), and any gaps.

Each transcript segment has the following structure:

```ts
interface TranscriptSegment {
  startMs: number;
  endMs: number;
  text: string;
  speaker?: string;
}
```

| Property | Description |
|---|---|
| `startMs` | Time when the speech starts. |
| `endMs` | Time when the speech ends. |
| `text` | The transcribed spoken words. |
| `speaker` | Speaker label, when available. |

**Note:** Timestamps are measured in milliseconds.

## Understanding Transcript Gaps

A gap represents a part of the recording where no transcript is available.

Each gap contains:

- `startMs`: Starting time of the gap in milliseconds.
- `endMs`: Ending time of the gap in milliseconds.
- `reason`: Explains why that part has no transcript.

Gaps can occur in situations such as:

- Transcription is disabled using `kind: "none"`.
- The recording does not contain an audio track.
- A transcription provider reports parts of the recording without transcript segments.

## Other Exports

The package also provides additional functions and types.

### Functions and constants

| Name | Description |
|---|---|
| `extractAudio()` | Extracts audio from a recording into a WAV file. |
| `defaultModelDir()` | Returns the default folder used to store local models. |
| `LOCAL_MODELS` | Provides information about the available local models. |
| `resolveThreads()` | Checks and resolves the number of CPU threads for local transcription. |

### Types

| Name | Description |
|---|---|
| `AudioTrack` | Type for selecting an audio track. |
| `LocalModelId` | Type for available local model names. |
| `TranscribeOptions` | Type for additional transcription options. |
| `TranscribeProgress` | Type for transcription progress updates. |
| `TranscribeResult` | Type for the complete transcription result. |
| `TranscriptGap` | Type for gaps in the transcript. |
| `TranscriptionConfig` | Type for selecting the transcription provider. |
| `TranscriptSegment` | Type for an individual transcript segment. |
| `LocalModel` | Type describing a local speech model. |
| `ModelFile` | Type describing a file belonging to a local model. |

## Error Classes

The package exports the following error classes:

| Error | Description |
|---|---|
| `NoAudioTrackError` | The recording does not contain the selected audio track. |
| `ModelNotInstalledError` | The required local model is not installed. |
| `ProviderError` | An error occurred while using a transcription provider. |
| `ChecksumError` | A downloaded model file failed its checksum verification. |
| `DownloadTooLargeError` | A model download exceeded its expected size. |
| `ModelWriteError` | A model file could not be saved to disk. |

## Requirements

- **Node.js:** Version 20.19 or newer.
- **Local transcription:** `sherpa-onnx-node` is an optional dependency used for local transcription.
- **FFmpeg:** Required to extract audio from recordings.

## FFmpeg Setup

This package requires FFmpeg to extract audio from audio and video recordings.

1. Install FFmpeg on your system.
2. Make sure FFmpeg is available in your system `PATH`.
3. If FFmpeg is installed in a different location, set the `CLIPY_FFMPEG` environment variable to its full path.

Example:

```bash
CLIPY_FFMPEG=/path/to/ffmpeg
```

On Windows, provide the full path to `ffmpeg.exe`.

## Development

To work on this package, run the following commands from its folder:

```bash
pnpm build
pnpm typecheck
pnpm test
```

These commands:

- Build the package.
- Check the TypeScript code.
- Run the tests.

---

**Package:** `@clipy/transcribe`  
**Purpose:** Audio and video transcription with local and online processing options.
