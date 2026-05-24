# babelfish

<center>
    <img src="https://32cf906.webp.li/2026/05/babelfish.png", width=120>
</center>

babelfish is a local real-time subtitle and translation app for macOS, designed for MPV and IINA users. It runs ASR, VAD, and machine translation locally, then renders live subtitles back into the player.

The project is not a pure player plugin. It is a macOS companion app plus lightweight MPV/IINA adapters:

```text
MPV Lua / IINA JavaScript
  -> localhost WebSocket
  -> babelfish daemon
       -> fsmn-vad
       -> Fun-ASR-Nano-2512 on MLX
       -> Hy-MT2 via llama.cpp
       -> subtitle event stream
  -> player overlay / ASS subtitles
```

## Goals

- Provide local real-time subtitles for videos played in MPV and IINA.
- Translate subtitles locally without sending audio or text to cloud APIs.
- Optimize for Apple Silicon users.
- Support original, translated, and bilingual subtitle display.
- Allow users to export generated subtitles as `.ass` or `.srt`.

## Model Stack

| Stage | Model / Runtime | Notes |
| --- | --- | --- |
| VAD | `fsmn-vad` | Small CPU-friendly VAD for speech segmentation. |
| ASR | `FunAudioLLM/Fun-ASR-Nano-2512` | Target ASR model. Apple path should use MLX when available. |
| Translation | `tencent/Hy-MT2-1.8B-1.25Bit-GGUF` | Runs through `llama.cpp` / `llama-server`. |
| Player UI | MPV Lua, IINA JavaScript | Thin adapters only; no model inference inside plugins. |

## Product Shape

The user installs `babelfish.app`, then installs the MPV and/or IINA plugin from the app.

The app handles:

- Model download and local cache.
- Local inference services.
- Subtitle session management.
- macOS permissions.
- Logs and diagnostics.
- Exporting `.ass` / `.srt`.

The player plugin handles:

- Reading playback state.
- Sending file path, playback time, pause/seek events to the daemon.
- Receiving subtitle events.
- Rendering live subtitles.

## Playback Modes

### Live Mode

Default mode. Subtitles appear while the video plays.

### Preprocess Mode

The daemon decodes ahead from the media file and prepares upcoming subtitle segments, reducing visible latency when possible.

### Export Mode

The app processes the whole file and writes `.ass` or `.srt`.

## Audio Input Strategy

1. File-based decoding, preferred.
   - The player sends media path and playback time.
   - The daemon reads audio using ffmpeg or AVFoundation.
   - This avoids system audio capture permissions.

2. System audio capture, fallback.
   - Used for streams or files that cannot be decoded directly.
   - Implemented via the bundled `babelfish-system-audio` ScreenCaptureKit helper on macOS.
   - Requires Screen Recording permission.

## Player Support

### MPV

MPV support is implemented as a Lua script. It connects to the local daemon and renders subtitles with ASS overlay events.

### IINA

IINA support is implemented as a JavaScript plugin. It uses IINA's plugin API and overlay system to render subtitles on top of the video.
The plugin menu includes controls to toggle subtitles, cycle display mode, and reconnect to the daemon.

## Runtime Plan

### MVP

- Python daemon.
- MLX ASR backend for Fun-ASR-Nano-2512 where possible.
- CPU VAD backend for `fsmn-vad`.
- `llama-server` for Hy-MT2 translation.
- MPV Lua plugin.
- IINA JavaScript plugin.

## Current MVP

This repository now includes a runnable first version:

- Local HTTP daemon at `http://127.0.0.1:8765`.
- Demo ASR/translation backend when model dependencies are not installed.
- Optional MLX/FunASR ASR backend hooks.
- Optional `llama.cpp` translation backend hook.
- MPV Lua adapter.
- IINA JavaScript adapter.
- Whole-file export endpoint and control-panel export form.
- macOS `.app` bundle builder.
- Plugin installer script.

The demo backend is intentional for app/plugin verification. To run real ASR/MT, install the model runtimes and set the environment variables below.

## Build and Run

Set up the Python environment with `uv`:

```sh
scripts/setup_env.sh base
```

`uv` is the recommended Python environment manager for this project.

For the Apple Silicon ASR path:

```sh
scripts/setup_env.sh mlx
```

For the official FunASR fallback path:

```sh
scripts/setup_env.sh funasr
```

Build the macOS app bundle:

```sh
scripts/build_app.sh
```

The app is created at:

```text
dist/babelfish.app
```

The app launcher starts the daemon with this priority:

1. bundled `.venv/bin/python` if present
2. `uv run python -m babelfish` if `uv` is installed
3. `/usr/bin/python3 -m babelfish` fallback

For a self-contained dev build, run `scripts/setup_env.sh base` or `scripts/setup_env.sh mlx` before `scripts/build_app.sh`; the resulting `.venv` is copied into the app bundle.

Install `llama.cpp` for Hy-MT2 translation:

```sh
scripts/setup_llama_cpp.sh
```

Hy-MT2 1.25bit requires the STQ kernel from llama.cpp PR #22836. If the Homebrew build fails with `invalid ggml type 42`, build the STQ branch:

```sh
scripts/build_llama_cpp_stq.sh
```

Start the Hy-MT2 translation server:

```sh
scripts/run_hymt2_server.sh
```

The script starts `llama-server` on `127.0.0.1:8080` with:

```sh
llama-server --hf tencent/Hy-MT2-1.8B-1.25Bit-GGUF --jinja -ngl 0
```

On current Homebrew builds this is passed as:

```sh
llama-server --hf-repo tencent/Hy-MT2-1.8B-1.25Bit-GGUF --jinja -ngl 0
```

With the Hy-MT2 server running, verify the translation backend:

```sh
scripts/smoke_test_llama.sh
```

Verify file-based audio decode through the daemon with MLX ASR:

```sh
scripts/smoke_test_file_decode_mlx.sh
```

Verify file-based audio decode with a real speech sample through MLX ASR:

```sh
scripts/smoke_test_file_speech_mlx.sh
```

The generic smoke test also verifies session export plus whole-file export:

```sh
scripts/smoke_test.sh
```

The macOS control panel also includes `Start Hy-MT2 Server` and `Stop Hy-MT2 Server`. Dev builds copy the STQ `llama-server` binary into the app bundle when `vendor/llama.cpp-stq/build/bin/llama-server` exists, so the installed app can launch the compatible translation server without a separate terminal.
The build also compiles the native ScreenCaptureKit helper when `swiftc` is available and bundles it as `Contents/Resources/bin/babelfish-system-audio`.

Install the app to `~/Applications`:

```sh
scripts/install_app.sh
```

Run the daemon directly during development:

```sh
scripts/run_daemon.sh
```

Check daemon health:

```sh
curl http://127.0.0.1:8765/health
```

Open the local control panel:

```text
http://127.0.0.1:8765
```

The control panel shows daemon status, model runtime availability, ffmpeg detection, and MPV/IINA plugin installation status. It can also install or update the player plugins.
It also exposes an explicit `Preload Models` action. Real ASR/MT models are not loaded during app startup, so the app can open quickly even when large model runtimes are installed.
For system audio capture, the control panel exposes `Request Screen Recording`, `Open Privacy Settings`, and `Test System Audio`. These actions call the bundled ScreenCaptureKit helper, open the macOS privacy page, and run a 1-second recording check after permission is granted.
Backend and playback settings are saved to `~/Library/Application Support/babelfish/config.json` and can be changed from the control panel. New MPV/IINA sessions inherit source language, target language, display mode, subtitle position, font size, and translation enable/disable from this config.

Install the player plugins:

```sh
scripts/install_plugins.sh
```

Verify the player adapters:

```sh
scripts/smoke_test_plugins.sh
```

Verify the native system audio helper and Screen Recording permission status:

```sh
scripts/smoke_test_system_audio.sh
```

If Screen Recording permission is granted for the built helper or app, this smoke test also records a 1-second WAV sample. If permission is not granted, it verifies that the permission state is surfaced correctly and skips recording.
The helper can also be invoked directly:

```sh
dist/bin/babelfish-system-audio request-permission
dist/bin/babelfish-system-audio record --duration 1 --output testdata/system_audio_smoke.wav
```

If MPV is installed, verify that the MPV Lua adapter loads inside a real MPV process and creates a daemon session:

```sh
scripts/smoke_test_mpv.sh
```

If IINA is installed, verify that the installed IINA plugin loads in a real IINA process and creates a daemon session:

```sh
scripts/smoke_test_iina.sh
```

MPV hotkeys:

| Key | Action |
| --- | --- |
| `b` | Toggle babelfish subtitles. |
| `B` | Cycle bilingual / translation / original display modes. |
| `Ctrl+b` | Reconnect to the local daemon. |

IINA plugin menu actions:

| Action | Description |
| --- | --- |
| Toggle Subtitles | Pause or resume babelfish overlay rendering. |
| Cycle Display Mode | Cycle bilingual / translation / original display modes. |
| Reconnect Daemon | Clear the current session and connect again. |

Both player adapters clear their session and reconnect automatically if the daemon restarts and the old session id returns `404`.

Plugin install locations:

```text
~/.config/mpv/scripts/babelfish.lua
~/Library/Application Support/com.colliderli.iina/plugins/babelfish.iinaplugin
```

## Runtime Configuration

Environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `BABELFISH_PORT` | `8765` | Local daemon port. |
| `BABELFISH_ASR_BACKEND` | `demo` | `demo`, `mlx`, `funasr`, or `auto`. |
| `BABELFISH_ASR_MODEL` | `mlx-community/Fun-ASR-Nano-2512-4bit` | MLX ASR model name. |
| `BABELFISH_FUNASR_DEVICE` | `cpu` | Device for official FunASR backend. |
| `BABELFISH_MT_BACKEND` | `demo` | `demo`, `llama`, or `auto`. |
| `BABELFISH_LLAMA_URL` | `http://127.0.0.1:8080` | `llama-server` base URL. |
| `BABELFISH_FFMPEG` | `/opt/homebrew/bin/ffmpeg` | ffmpeg path for file audio extraction. |

Playback settings are normally managed from the control panel:

| Setting | Default | Description |
| --- | --- | --- |
| Source language | `auto` | ASR source language hint. |
| Target language | `Chinese` | Translation target for new player sessions. |
| Display mode | `bilingual` | `original`, `translation`, or `bilingual`. |
| Subtitle position | `bottom` | `top`, `middle`, or `bottom`. |
| Font size | `34` | Main subtitle font size. |
| Translation | `enabled` | Disable to show original ASR subtitles only. |
| Audio input | `file decode` | `file`, `auto`, or `system`; `system` uses the bundled ScreenCaptureKit helper and requires Screen Recording permission. |

Example real-model direction:

```sh
export BABELFISH_ASR_BACKEND=mlx
export BABELFISH_ASR_MODEL=mlx-community/Fun-ASR-Nano-2512-4bit
export BABELFISH_MT_BACKEND=llama
export BABELFISH_LLAMA_URL=http://127.0.0.1:8080
scripts/run_daemon.sh
```

In a separate terminal, run Hy-MT2 with `llama-server` using the compatible `llama.cpp` build required by the model.

Optional Python runtime installs:

```sh
python3 -m pip install -e '.[mlx]'
python3 -m pip install -e '.[funasr]'
```

The MLX model card for `mlx-community/Fun-ASR-Nano-2512-4bit` documents `pip install -U mlx-audio-plus` and `Model.from_pretrained("mlx-community/Fun-ASR-Nano-2512-4bit")` as the intended local usage.

## Local API

Create a player session:

```sh
curl -X POST http://127.0.0.1:8765/v1/sessions \
  -H 'Content-Type: application/json' \
  -d '{"player":"mpv","media_path":"/path/to/video.mkv","position":0,"paused":false}'
```

Fetch current subtitle:

```sh
curl 'http://127.0.0.1:8765/v1/sessions/<id>/subtitle?position=12.3'
```

Export generated subtitles:

```sh
curl 'http://127.0.0.1:8765/v1/sessions/<id>/export?format=srt'
curl 'http://127.0.0.1:8765/v1/sessions/<id>/export?format=ass'
```

Process a whole local media file and return a subtitle file:

```sh
curl -X POST http://127.0.0.1:8765/v1/export/file \
  -H 'Content-Type: application/json' \
  -d '{"media_path":"/path/to/video.mkv","format":"srt"}' \
  -o video.babelfish.srt
```

Preload configured models:

```sh
curl -X POST http://127.0.0.1:8765/v1/models/preload \
  -H 'Content-Type: application/json' \
  -d '{"target":"asr"}'
```

Request Screen Recording permission for system audio capture:

```sh
curl -X POST http://127.0.0.1:8765/v1/system-audio/request-permission
```

Open the macOS privacy settings page or run a short system-audio recording self-test:

```sh
curl -X POST http://127.0.0.1:8765/v1/system-audio/open-settings
curl -X POST http://127.0.0.1:8765/v1/system-audio/test-recording \
  -H 'Content-Type: application/json' \
  -d '{"duration":1}'
```

Run the local smoke test after the daemon is running:

```sh
scripts/smoke_test.sh
```

Run the optional MLX ASR smoke test after model download:

```sh
scripts/smoke_test_mlx.sh
```

### Product Version

- macOS Swift/SwiftUI menu bar app.
- Managed local daemon.
- Automatic model install/update.
- Packaged MPV/IINA plugin installer.
- Optional native/Rust daemon after MVP validation.

## References

- Fun-ASR-Nano-2512: https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512
- Fun-ASR-Nano MLX 4bit: https://huggingface.co/mlx-community/Fun-ASR-Nano-2512-4bit
- Hy-MT2 GGUF: https://huggingface.co/tencent/Hy-MT2-1.8B-1.25Bit-GGUF
- llama.cpp server: https://www.mintlify.com/ggml-org/llama.cpp/inference/server
- IINA plugin system: https://iina.io/plugins/
- ScreenCaptureKit: https://developer.apple.com/documentation/ScreenCaptureKit
