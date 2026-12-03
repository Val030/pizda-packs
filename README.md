# P.I.Z.D.A. packs

Public binary packs for [P.I.Z.D.A.](https://github.com/Val030) — offline
Russian dictation and file transcription on CPU.

The application source code is not published here. This repository only
redistributes the model and media packs used by the app.

## Release assets

- `gigaam_v3_e2e_rnnt_encoder_int8.onnx`
- `gigaam_v3_e2e_rnnt_decoder.onnx`
- `gigaam_v3_e2e_rnnt_joint.onnx`
- `gigaam_v3_e2e_rnnt_tokens.txt`
- `silero_vad.onnx`
- `pyannote_segmentation.onnx`
- `wespeaker_en_voxceleb_resnet34.onnx`
- `3dspeaker_speech_eres2net_sv_en_voxceleb_16k.onnx`
- `ffmpeg-n8.1.3-1018-g945159fc5b-win64-lgpl-8.1.zip`

Every file is pinned by size and SHA-256 in the application pack registry.

## Licenses

- GigaAM v3 E2E RNN-T (ONNX): MIT
- Silero VAD v4: MIT
- pyannote segmentation 3.0: MIT
- WeSpeaker ResNet34: Apache-2.0
- ERes2Net (3D-Speaker): Apache-2.0
- FFmpeg: LGPL-2.1-or-later (BtbN build)

See `THIRD_PARTY_NOTICES.md` and `LICENSE` in this repository.
