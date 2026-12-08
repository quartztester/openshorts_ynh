# Administering OpenShorts

## Prerequisites & hardware reality

- **amd64 only** (mediapipe has no aarch64 wheel at the pinned version).
- **~4 GB free disk** for the venv + node builds, plus the Whisper model
  (~0.5–3 GB by size). `ram.build` peaks around 3 GB during install.
- CPU-only: expect **5–8 minutes of processing per 8 minutes of source
  video** (upstream's own estimate).
- The LLM endpoint must be reachable **from the server**, not from your
  browser. A local Ollama on another box works; a laptop-only Ollama does not.
- Must be installed at the **root of a domain** (path `/`). Uploads go
  through YunoHost SSO, so install with a permission group you belong to.

## Install-time questions

| Question | Notes |
|---|---|
| LLM base URL | OpenAI-compatible endpoint, e.g. `http://ollama:11434/v1`. Leave empty to use Gemini only. |
| LLM model | Model name on that server (e.g. `qwen2.5:14b`). |
| LLM API key | Only if the server checks one. |
| Gemini API key | Optional; needed for layout picking / silent videos. |
| Whisper model | `small` default (~1 GB RAM at int8); `medium`/`large-v3` need more. |

## Local patches (vs. upstream)

This package is not vanilla upstream; it carries deliberate deltas that
survive upgrades. When bumping the pinned source commit, re-verify each:

- `patches/main.patch` — long-audio transcription is span-chunked at VAD
  silence gaps (`TRANSCRIBE_SPAN_MINUTES`, default 20). Upstream computes the
  log-Mel spectrogram of the whole file in one STFT call: multi-hour uploads
  peaked at 7–9 GB and the kernel OOM killer killed the service (once taking
  MariaDB with it). Paired with `MemoryMax=10G` in the systemd unit.
- `scripts/install`/`scripts/upgrade` sed patches — 4 GB upload cap
  (backend + UI label + nginx body size; remember Cloudflare's plan cap
  applies first when proxied), and the key-gate fix so a local
  OpenAI-compatible LLM needs no Gemini/Upload-Post key.

## First steps after install

1. Log in through SSO and open **Clip Generator**.
2. Submit a short (1–2 min) test video first — it exercises the whole chain
   (download → transcript → LLM moment pick → reframe → captions) for a few
   CPU-minutes.
3. Confirm the job log shows the transcript step passing; that proves the
   Whisper model and the LLM endpoint are both healthy.
4. Jobs are processed one at a time on CPU — don't queue a marathon.

## Ports

| Purpose | Variable | Default | Exposed publicly? |
|---|---|---|---|
| FastAPI backend (uvicorn) | `__port_main__` | 24682 | No — loopback only, reached via nginx |
| Remotion render service | `__port_render__` | 3101 | No — loopback only; nginx proxies `/render/` and `/output/` to it |

Neither port is published in the firewall. Both listen on 127.0.0.1.

## Routine settings

Keys and models live in app settings; the env file
(`/var/www/__APP__/env`, mode 600) is rendered from them:

```
yunohost app setting __APP__ gemini_api_key -v "AIza..."
yunohost app setting __APP__ whisper_model  -v "medium"
```

Re-render env + restart after changing them:

```
yunohost app upgrade __APP__ -u /var/www/__APP__ --no-safety-backup   # or:
sed -i 's/^WHISPER_MODEL=.*/WHISPER_MODEL=medium/' /var/www/__APP__/env && systemctl restart __APP__
```

CPU knobs in the same file: `WHISPER_DEVICE`, `WHISPER_COMPUTE` (`int8`
default), `FFMPEG_ENCODER` (`x264`; set `auto` if you add a GPU).

## Updates

`yunohost app upgrade __APP__` re-downloads the pinned upstream tarball only
if you upgrade from a **custom app URL** pointing at a newer package commit.
The venv and node builds are rebuilt in place (pip/npm network needed);
jobs, uploads, and model caches survive — they live in the data dir.

## Data & identity

- `__DATA_DIR__` holds `output/` (all jobs and clips), `uploads/`, and
  `.cache/huggingface` (Whisper weights). Backed up with the app.
- `install_dir/env` (keys) and the two systemd units are also backed up.
- The venv and node_modules are **not** backed up — restore rebuilds them.
- `output/` and `uploads/` are symlinks from the install dir into the data
  dir; the app writes through them.

## Troubleshooting

| Symptom | Cause & fix |
|---|---|
| Job fails at "moment detection" with a connection error | The LLM endpoint isn't reachable **from the server** (browser access is irrelevant). `curl -s $LLM_BASE_URL/models` as root; fix firewall/DNS or set `llm_base_url` to an address the box can route to. |
| Job fails instantly, log mentions `response_format`/JSON | Older OpenAI-compatible servers reject strict JSON schema mode; the app retries with `json_object` automatically. If it still fails, pick a model that follows JSON instructions (e.g. a Qwen/Llama instruct model ≥ 8B). |
| `/videos/...` clips 404 after a restore | The job dirs were archived but the restore predates this package's symlink fix — check `ls -l /var/www/__APP__/output` points at `__DATA_DIR__/output`, then `systemctl restart __APP__ __APP__-render`. |
| Dashboard loads, API calls 502 | `systemctl status __APP__` — usually the venv was interrupted mid-install. Re-run `yunohost app upgrade __APP__` to finish the pip install. |
| Render (Remotion) fails with browser download error | The renderer downloads a headless Chromium under `HOME=__DATA_DIR__` on first render. Offline box: pre-seed `__DATA_DIR__/.remotion/`, or allow egress once. |
| Whisper OOM (job killed, dmesg shows oom-kill) | Drop `WHISPER_MODEL` to `small`/`base` or keep `WHISPER_COMPUTE=int8`. |
| 413 on upload | nginx `client_max_body_size` is 2048M; larger files → upload via scp into `__DATA_DIR__/uploads/` and pick "local file" — or raise the cap in `/etc/nginx/conf.d/<domain>.d/__APP__.conf`. |
| Memory pressure while a job runs | Torch + Whisper + YOLO overlap for the first ~60 s of a job. Trim the biggest RSS holder (`ps aux --sort=-rss`) rather than killing the job mid-render. |
