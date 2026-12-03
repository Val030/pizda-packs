# THIRD_PARTY_NOTICES

P.I.Z.D.A. использует следующие сторонние компоненты. Полные тексты лицензий
доступны по ссылкам и в исходных репозиториях.

## Приложение и библиотеки

| Компонент | Лицензия | Ссылка |
|---|---|---|
| Tauri 2 | MIT / Apache-2.0 | https://github.com/tauri-apps/tauri |
| Svelte 5 | MIT | https://github.com/sveltejs/svelte |
| Vite | MIT | https://github.com/vitejs/vite |
| Inter (шрифт) | OFL-1.1 | https://github.com/rsms/inter |
| ONNX Runtime (через sherpa-onnx) | MIT | https://github.com/microsoft/onnxruntime |
| sherpa-onnx | Apache-2.0 | https://github.com/k2-fsa/sherpa-onnx |
| Handy (идеи очистки филлеров) | MIT | https://github.com/cjpais/Handy |
| `handy-recorder` | MIT | https://crates.io/crates/handy-recorder |
| `zip`, `ureq`, `hound`, `regex`, `serde` | MIT / Apache-2.0 | crates.io |

## Модели

| Модель | Лицензия | Источник |
|---|---|---|
| Silero VAD v4 | MIT | https://github.com/snakers4/silero-vad |
| GigaAM v3 E2E RNN-T (ONNX, Smirnov75) | MIT | https://huggingface.co/Smirnov75/GigaAM-v3-sherpa-onnx |
| pyannote segmentation 3.0 (ONNX) | MIT | https://huggingface.co/pyannote/segmentation-3.0 |
| WeSpeaker ResNet34 (VoxCeleb, ONNX) | Apache-2.0 | https://github.com/wenet-e2e/wespeaker |
| ERes2Net (3D-Speaker, VoxCeleb, ONNX) | Apache-2.0 | https://github.com/alibaba-damo-academy/3D-Speaker |

ONNX-сборки моделей диаризации распространяются в релизе sherpa-onnx
(https://github.com/k2-fsa/sherpa-onnx/releases/tag/speaker-recongition-models).

Модели не входят в установщик: они скачиваются отдельно и остаются в папке
моделей пользователя.

## ffmpeg

`ffmpeg.exe` и `LICENSE.txt` берутся из LGPL-сборки BtbN/FFmpeg-Builds:

- Сборка: `autobuild-2026-11-30-12-45`, asset
  `ffmpeg-n8.1.3-1018-g945159fc5b-win64-lgpl-8.1.zip`.
- Архив: SHA-256 `A38F0E8A…8E02BC`.
- Лицензия: **LGPL-2.1-or-later** (без GPL-компонентов).
- Источник: https://github.com/FFmpeg-Builds/FFmpeg-Builds
- Исходники FFmpeg: https://ffmpeg.org/download.html

`ffmpeg.exe` устанавливается отдельно в папку моделей, рядом кладётся
`LICENSE.txt`; пользователь может заменить бинарник своей сборкой.

## Звуки

Встроенные WAV (`start`, `stop`, `next_line`, `error`) — короткие сигналы
приложения, скомпилированные в exe через `include_bytes!`. `error.wav`
сконвертирован из `error.mp3`, добавленного в проект (PCM s16le, 44.1 кГц,
mono, 1.98 с).

## Заимствованные идеи и код

- Визуальный язык оверлея вдохновлён Handy (идея, не код).
- Обработка филлеров (удаление хвостовой пунктуации и передача заглавной
  следующему слову) адаптирована из Handy (`src-tauri/src/audio_toolkit/text.rs`,
  MIT, автор cjpais и участники проекта).
- Если в коде появятся другие фрагменты Handy / govorun-lite / diktovka, их
  авторы и лицензии будут указаны здесь до релиза.
