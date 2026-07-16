<!-- Transcribe .m4a files with local pre-processing + pyannote diarization + cloud STT. Requires provider API keys in your shell env: GEMINI_API_KEY, ELEVENLABS_API_KEY, DEEPGRAM_API_KEY, GROQ_API_KEY. -->

# Transcribe Discussions

Transcribe `.m4a` audio files with denoise + pyannote diarization + cloud STT.

## Pipeline (per file)
1. **Normalize + denoise** — FFmpeg afftdn, 16kHz mono WAV
2. **Silence stripping** — compress gaps >2.5s to 0.5s, build timestamp remap table
3. **Pyannote 3.1 diarization** — speaker boundaries via the [asr-quality](https://github.com/lakshmi-pedapudi/asr-quality) package (MPS-accelerated, ~1-10min)
4. **Cloud STT** — provider chain with automatic fallback
5. **Remap timestamps** — compressed audio time back to original audio time
6. **Merge** — pyannote speaker labels + cloud text → named-speaker SRT

## Usage
```bash
python3 discussions/transcribe.py                              # all new files
python3 discussions/transcribe.py --file "Voice 260309_092957.m4a"   # single file
python3 discussions/transcribe.py --force                      # reprocess existing
python3 discussions/transcribe.py --no-diarize                 # skip pyannote (faster)
python3 discussions/transcribe.py --no-preprocess              # skip denoise + silence strip
python3 discussions/transcribe.py --audio-dir /path            # custom audio dir
python3 discussions/transcribe.py --lang en                    # force language (hi/te/en)
```

## Folder layout
```
discussions/
├── audio/           <- .m4a input files
├── transcripts/     <- .srt outputs
└── transcribe.py
```

## One-time diarization setup
1. Accept terms: https://hf.co/pyannote/segmentation-3.0 + speaker-diarization-community-1
2. Create HF token (Read scope): https://hf.co/settings/tokens
3. `export HF_TOKEN="hf_..."` in `~/.zshrc`
4. `cd <path-to-asr-quality> && python setup_models.py`

After this, diarization runs fully offline. `--no-diarize` works without any setup.

## Notes
- Script is idempotent — safe to re-run, skips files with existing .srt/.txt
- Pyannote on 3h files: ~5-15 min on M1/M2 MPS. Use `--no-diarize` for quick runs.
- Gemini 2.0 Flash: uploads via Files API, ~30-90s per file.
- `transcribe.py` delegates diarization to the asr-quality package (single source of truth)
