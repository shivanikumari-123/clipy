# @clipy/transcribe

`@clipy/transcribe` is a package that converts audio from a recording into text. It works with both audio and video files.

It also adds timestamps to the text so you can see when each part was spoken.

You can use a local speech model on your computer or connect to an online transcription service using your own API key.

## Features

- **Local transcription:** Convert speech into text on your computer. Your audio stays on your device.
- **Online transcription:** Use services like Deepgram, AssemblyAI, Gemini, and others.
- **Timestamp support:** Each part of the transcript has a start time and an end time.
- **Speaker detection:** Get speaker labels when using supported services.
- **Audio track selection:** Choose one audio track or mix all tracks together.
- **Progress updates:** Check how much of the transcription is complete.
- **Cancel support:** Stop transcription when needed.

## Supported transcription options

The package supports the following options:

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

Online services need your own API key. When you use them, the audio is sent to the selected service.

## Audio privacy

The package handles audio differently depending on the selected transcription option.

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

Online transcription requires your own API key. The package does not log API keys, response bodies, or transcript text.

## Local speech models

Clipy provides two models for local transcription:

| Model | Description | Download size |
|---|---|---:|
| `english-fast` | Parakeet model for English speech. | About 104 MB |
| `multilingual` | Whisper model for multiple languages. | About 161 MB |

The models are not downloaded automatically. The application or CLI should ask the user before downloading a model.

## Downloading and checking local models

You can download a model using `downloadModel()`. The application or CLI should ask the user for permission before downloading it.

```ts
import { downloadModel, modelStatus } from "@clipy/transcribe";

// Check whether the English model is installed.
const englishStatus = modelStatus("english-fast");
console.log(englishStatus.installed);
console.log(englishStatus.dir);

// Download the English model if needed.
if (!englishStatus.installed) {
  await downloadModel("english-fast");
}

// Check the multilingual model.
const multilingualStatus = modelStatus("multilingual");
console.log(multilingualStatus.installed);

// Download the multilingual model if needed.
if (!multilingualStatus.installed) {
  await downloadModel("multilingual");
}
```

`modelStatus()` returns:

- `installed`: Whether the model is installed and its required files are present.
- `dir`: The folder where the model is stored.

`downloadModel()` returns the model folder after a successful download. It also supports progress updates and cancellation.

The package verifies downloaded files using SHA-256 checksums.

## Getting started

You can use the `transcribe()` function to process a recording.

Here is a simple example:

```ts
import { transcribe } from "@clipy/transcribe";

const result = await transcribe(
  "recording.mp4",
  { kind: "none" }
);

console.log(result);
```

This example skips transcription.

To use Deepgram, provide your API key:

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

## Using local transcription

You can also transcribe audio without sending it to an online service.

First, download a model:

```ts
import { downloadModel, transcribe } from "@clipy/transcribe";

await downloadModel("english-fast");

const result = await transcribe(
  "recording.mp4",
  {
    kind: "local",
    model: "english-fast",
  }
);

console.log(result.segments);
```

The model must be downloaded before you use it.

Model files are checked using SHA-256 checksums to make sure they are correct.

## Transcription options

You can pass extra options to control how transcription works.

| Option | Description |
|---|---|
| `signal` | Stops transcription when needed. |
| `modelDir` | Sets the folder where models are stored. |
| `onProgress` | Shows updates during transcription. |
| `audioTrack` | Selects an audio track or uses `"mix"` for all tracks. |
| `threads` | Sets the number of CPU threads used by the local model. |
| `speechEngine` | Sets the path to the local speech engine. |
| `diarize` | Requests speaker labels from supported services. |

Speaker labels are currently supported only by Deepgram and AssemblyAI.

## Understanding the result

After transcription, the function returns a result with transcript segments, the engine used, the language (if available), and any gaps.

Each transcript segment contains:

```ts
interface TranscriptSegment {
  startMs: number;
  endMs: number;
  text: string;
  speaker?: string;
}
```

- `startMs`: When the speech starts.
- `endMs`: When the speech ends.
- `text`: The spoken words.
- `speaker`: The speaker's label, if available.

The time values are in milliseconds.

### Understanding gaps

The package also returns `gaps`. A gap represents a part of the recording where no transcript is available.

Each gap contains:

- `startMs`: The starting time of the gap in milliseconds.
- `endMs`: The ending time of the gap in milliseconds.
- `reason`: Explains why that part has no transcript.

For example, gaps can appear when:

- Transcription is turned off using `kind: "none"`.
- The recording does not contain an audio track.
- A transcription provider reports parts of the recording without transcript segments.

## Other exported functions and types

The package also provides the following functions and types:

| Name | Description |
|---|---|
| `extractAudio()` | Extracts audio from a recording into a WAV file. |
| `defaultModelDir()` | Returns the default folder used to store local models. |
| `LOCAL_MODELS` | Provides information about the available local models. |
| `resolveThreads()` | Checks and resolves the number of CPU threads for local transcription. |
| `AudioTrack` | Type for selecting an audio track. |
| `LocalModelId` | Type for the available local model names. |
| `TranscribeOptions` | Type for additional transcription options. |
| `TranscribeProgress` | Type for transcription progress updates. |
| `TranscribeResult` | Type for the complete transcription result. |
| `TranscriptGap` | Type for gaps in the transcript. |
| `TranscriptionConfig` | Type for selecting the transcription provider. |
| `TranscriptSegment` | Type for an individual transcript segment. |
| `LocalModel` | Type describing a local speech model. |
| `ModelFile` | Type describing a file belonging to a local model. |

### Error classes

The package also exports these errors:

| Error | Description |
|---|---|
| `NoAudioTrackError` | The recording does not contain the selected audio track. |
| `ModelNotInstalledError` | The required local model is not installed. |
| `ProviderError` | An error occurred while using a transcription provider. |
| `ChecksumError` | A downloaded model file failed its checksum verification. |
| `DownloadTooLargeError` | A model download exceeded its expected size. |
| `ModelWriteError` | A model file could not be saved to disk. |

## Requirements

- Node.js version 20.19 or newer.
- `sherpa-onnx-node` is an optional dependency used for local transcription.

## FFmpeg requirement

This package requires FFmpeg to extract audio from recordings.

Install FFmpeg and make sure it is available in your system PATH.

If FFmpeg is installed in a different location, set the `CLIPY_FFMPEG` environment variable to its full path.

For example:

```bash
CLIPY_FFMPEG=/path/to/ffmpeg
```

On Windows, use the full path to `ffmpeg.exe`.

## Development

If you want to work on this package, run these commands from its folder:

```bash
pnpm build
pnpm typecheck
pnpm test
```

These commands:

- Build the package.
- Check the TypeScript code.
- Run the tests.
