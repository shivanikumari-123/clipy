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

## Local speech models

Clipy provides two models for local transcription:

| Model | Description | Download size |
|---|---|---:|
| `english-fast` | Parakeet model for English speech. | About 104 MB |
| `multilingual` | Whisper model for multiple languages. | About 161 MB |

The models are not downloaded automatically. The application or CLI asks the user before downloading a model.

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
import { downloadModel } from "@clipy/transcribe";

await downloadModel("english-fast");
```

Then use that model:

```ts
const result = await transcribe(
  "recording.mp4",
  {
    kind: "local",
    model: "english-fast",
  }
);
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

The package also returns gaps. A gap tells you which part of the recording has no transcript and why.

## Requirements

- Node.js version 20.19 or newer.
- `sherpa-onnx-node` is an optional dependency used for local transcription.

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
