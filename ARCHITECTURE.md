# Architecture

## Current system

The project is a two-process text-classification prototype with static HTML clients. The previously documented Whisper-cloud audio pipeline is not active in the current source: `transcribeAudio()` always throws an unavailable error and `/api/full-analysis` returns 503.

```mermaid
flowchart LR
  user[User] --> ui[index.html / realtime-client.html / perfect-client.html]
  ui -->|typed text or browser Web Speech transcript| node[Node.js Express\nport 3000]
  node -->|POST text JSON| py[FastAPI classifier\nport 8000]
  py --> model[Transformers pipeline\nHugging Face model]
  model --> py
  py --> node
  node -->|labels, scores, rule label, report, chart data| ui
  upload[Audio file upload] --> api[POST /api/full-analysis]
  api --> stub[Whisper service stub\nthrows unavailable error]
  stub -->|503 and alternatives| ui
```

## Request flow

### Text and browser voice
1. User types text or speaks through the browser Web Speech API in one of the HTML clients.
2. The browser posts recognized/submitted text as JSON to `/api/text-analysis`.
3. `routes/analysis.js` validates non-empty text and calls `services/classifierService.js`.
4. Axios posts to `CLASSIFIER_URL` (default `http://localhost:8000/predict`).
5. `classifier_server.py` loads the `dsuram/distilbert-mentalhealth-classifier` Transformers pipeline at startup and returns label/score pairs.
6. `utils/riskAnalysis.js` applies fixed label/score thresholds and creates report/chart data.

### Uploaded audio
The route uses Multer memory storage, allows one file up to 25 MB, and calls `services/whisperService.js`. That service currently throws a fixed unavailable error before making an upstream request. The route returns 503 with alternatives. Do not describe it as a functioning Whisper pipeline.

## Components

- `server.js`: dotenv, Express, CORS, JSON parser, static hosting, Node health endpoint, router, error handler.
- `routes/analysis.js`: text and file-upload routes.
- `services/classifierService.js`: Node-to-FastAPI client.
- `services/whisperService.js`: currently disabled transcription stub.
- `utils/riskAnalysis.js`: rule-based categories, report text, chart formatting.
- `classifier_server.py`: FastAPI endpoint and Hugging Face Transformers model.
- HTML files: dashboard and voice/text clients.

## Data and limitations

There is no database or application-level persistence. The Node and Python code log excerpts of submitted text, CORS is permissive, API requests are unauthenticated, and browser speech recognition may have browser-vendor processing implications. Do not assume the interface's “privacy first” language means no data leaves the browser or appears in logs. The model and risk thresholds are not clinically validated.

