# SentinelLog — Real-Time Log Anomaly & Threat Detection

SentinelLog is a real-time system log anomaly detection platform built around a fine-tuned **DistilBERT** transformer. It classifies raw system/security log lines (SSH, sudo, kernel, firewall, HDFS, etc.) as **Normal** or **Anomaly**, attaches a likely attack category (brute force, privilege escalation, port scan, DoS, OOM kill, intrusion), and explains *why* a line was flagged using SHAP and gradient-based token attribution — all served through a FastAPI backend with a live React dashboard on top.

It was built to answer a simple question: can a small, fast transformer catch security-relevant anomalies in log streams with low enough latency to be useful in near real time, while still telling a human *which tokens* drove the decision?

## Highlights

- **Fine-tuned DistilBERT classifier** — retains ~97% of BERT's language understanding at ~60% of the inference cost, which matters when you're scoring a continuous log stream.
- **Log-aware pre-tokenizer** — normalizes IPs, timestamps, hex values, PIDs, paths, and log levels into semantic placeholder tokens (`<IP>`, `<TIME>`, `<HEX>`, ...) so the model learns log *structure* instead of memorizing specific values.
- **Class-weighted training** — anomalies are weighted 3x heavier in the loss function, because in a security context a missed attack (false negative) is far costlier than a false alarm.
- **Explainability built in** — SHAP-based token attribution (`explain.py`) and a lightweight gradient-norm fallback surface the top tokens that pushed a prediction toward "Anomaly".
- **FastAPI backend** — `/predict`, `/predict/batch`, `/stream` (Server-Sent Events), and `/health` endpoints, with sub-200ms inference latency per log line.
- **Live streaming mode** — tails a real system log (`/var/log/auth.log`) when available, or falls back to a realistic synthetic log generator so the dashboard always has something to show.
- **React + Recharts dashboard** (`sentinellog-ui/`) — real-time threat feed, confidence charts, token explanations, and history.

## Architecture

```
                 ┌────────────────────┐
   log stream ──▶│ LogAwarePreTokenizer│  normalizes IPs / timestamps / hex / paths
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
                 │  DistilBERT model  │  binary classification (Normal / Anomaly)
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
                 │ Heuristic classifier│ maps anomalies → attack type
                 └─────────┬──────────┘
                           ▼
        ┌──────────────────────────────────┐
        │   FastAPI (api.py)                │  /predict  /predict/batch  /stream  /health
        └─────────────────┬──────────────────┘
                           ▼
        ┌──────────────────────────────────┐
        │   React dashboard (sentinellog-ui/)  │  live feed, charts, token explanations
        └──────────────────────────────────┘
```

## Project structure

```
SentinelLog/
├── api.py                 # FastAPI backend — inference, streaming, health check
├── config.py               # Central Config dataclass (hyperparameters, paths, special tokens)
├── dataset.py               # Synthetic data generator + HDFS/BGL loaders + DataLoader builders
├── pretokenizer.py           # LogAwarePreTokenizer — regex-based log normalization
├── model.py                 # Tokenizer/model construction (DistilBERT + custom special tokens)
├── train.py                 # Training loop — warmup scheduling, class-weighted loss, best-F1 checkpointing
├── evaluate.py               # Test-set evaluation — metrics, confusion matrix, training curves
├── explain.py                # SHAP + gradient-based token attribution for predictions
├── infer.py                  # Simple single-line / batch inference wrapper
├── live_monitor.py            # CLI tool that streams sample logs to the API and prints alerts
├── dashboard.html             # Standalone static dashboard (no build step required)
├── sentinellog-ui/               # React + Recharts dashboard (Create React App)
│   ├── src/App.js
│   └── public/
├── requirements.txt
└── SentinelLog_Documentation.md   # Deep-dive design notes (model choice, latency analysis, future scope)
```

## Getting started

### Prerequisites

- Python 3.11+ (also tested on 3.14)
- Node.js 18+ and npm (only needed for the `sentinellog-ui/` dashboard)
- Optional: a CUDA-capable GPU (the code runs fine on CPU, just slower to train)

### 1. Clone and install backend dependencies

```bash
git clone https://github.com/<your-username>/SentinelLog.git
cd SentinelLog
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Train the model

By default, training runs on generated synthetic log data so you can try the whole pipeline with no external dataset:

```bash
python train.py
```

To train on the real HDFS dataset from [Loghub (Zenodo)](https://zenodo.org/record/8196385) instead:

1. Download and extract `HDFS_1.tar.gz`.
2. Place `HDFS.log_structured.csv` (as `HDFS.log`) and `anomaly_label.csv` under a `data/HDFS/` directory.
3. Run:
   ```bash
   python train.py --hdfs --hdfs-log data/HDFS/HDFS.log --hdfs-labels data/HDFS/anomaly_label.csv
   ```

Before training, set `CHECKPOINT_DIR` in `config.py` to a path on your machine — it currently points to a placeholder local path and needs to be updated for your environment.

### 3. Evaluate

```bash
python evaluate.py
```

This prints a classification report and saves a confusion matrix, training curves, and `eval_results.json` to the checkpoint directory.

### 4. Run the API

```bash
export SENTINELLOG_CHECKPOINT=./checkpoints/sentinellog_checkpoint   # path to your trained checkpoint
uvicorn api:app --host 0.0.0.0 --port 8000 --reload
```

If no checkpoint is found, the API automatically falls back to a rule-based heuristic classifier so it still runs end-to-end.

Key endpoints:

| Method | Endpoint          | Description                                      |
|--------|-------------------|---------------------------------------------------|
| GET    | `/health`         | Model load status and device (CPU/GPU)             |
| POST   | `/predict`        | Classify a single log line                          |
| POST   | `/predict/batch`  | Classify up to 64 log lines in one request           |
| GET    | `/stream`         | Server-Sent Events stream of live/synthetic logs      |

### 5. Run the dashboard

**Option A — React dashboard (recommended):**

```bash
cd sentinellog-ui
npm install
npm start
```

Opens at `http://localhost:3000` and talks to the API at `http://localhost:8000`.

**Option B — Static dashboard:**

Just open `dashboard.html` directly in a browser (with the API running on port 8000).

### 6. Try the live monitor (optional)

A terminal-based demo that streams sample log lines to the running API and prints color-coded alerts:

```bash
python live_monitor.py
```

## How it works

1. **Pre-tokenization** (`pretokenizer.py`) — raw log lines are normalized so that dynamic values (IPs, PIDs, hex addresses, timestamps, months, file paths, log levels, generic numbers) become fixed placeholder tokens. This keeps the model focused on *structure*, not memorized values.
2. **Classification** — the normalized text is tokenized and passed through the fine-tuned DistilBERT sequence classifier, producing a Normal/Anomaly probability.
3. **Attack typing** — for lines flagged as anomalies, a lightweight regex heuristic (`api.py`) assigns a likely category (Brute Force, Privilege Escalation, Port Scan, DoS, OOM Kill, Intrusion) for easier triage.
4. **Explanation** — `explain.py` computes SHAP token attributions (or a gradient-norm fallback) so the top contributing tokens for a decision can be surfaced to the analyst.

More detail on model choice, training setup, and latency/throughput analysis is in [`SentinelLog_Documentation.md`](./SentinelLog_Documentation.md).

## Roadmap

- ONNX export + INT8 quantization for sub-20ms CPU inference
- Kafka/WebSocket ingestion instead of HTTP polling for higher throughput
- Native multi-class attack classification (replacing the current heuristic)
- Unsupervised/continual learning for zero-day pattern detection

## License

No license has been added yet — add one (e.g. MIT) before treating this as open source.
