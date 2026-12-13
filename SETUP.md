# Setup guide

## Prerequisites

- Node.js 18+ and npm
- Python 3 and pip
- Network access to download the Hugging Face Transformers model at first classifier startup

The checked-in `requirements.txt` includes PyTorch/Transformers-related packages but omits `fastapi` and `uvicorn`, both imported by `classifier_server.py`. Install them separately unless they are already in your Python environment:

```sh
python -m pip install -r requirements.txt
python -m pip install fastapi uvicorn
```

## Start the Python classifier

From the repository root:

```sh
python classifier_server.py
```

This starts FastAPI on `0.0.0.0:8000`, loads `dsuram/distilbert-mentalhealth-classifier`, and exposes `/health`, `/predict`, and `/docs`.

## Start the Node API

In a second terminal:

```sh
npm install
npm start
```

Node listens on `PORT` or defaults to `3000`. The classifier client uses `CLASSIFIER_URL` or defaults to `http://localhost:8000/predict`. Put optional configuration in an ignored `.env` file or set environment variables in the shell. There is no `.env.example`; `HF_TOKEN` is not used by the current transcription stub.

PowerShell example:

```powershell
$env:PORT = "3000"
$env:CLASSIFIER_URL = "http://localhost:8000/predict"
npm start
```

## Current interface flow

Open `http://localhost:3000/` for the status page. It links to `realtime-client.html` and `perfect-client.html`. Both use browser Web Speech API voice recognition and send recognized text to `/api/text-analysis`; the perfect client also accepts typed text. Browser speech recognition support and data handling vary between browsers.

`POST /api/full-analysis` accepts an in-memory audio upload, but the actual `services/whisperService.js` implementation always returns an unavailable error, so the route responds `503`. The old Hugging Face Whisper token setup is obsolete for this source state.

## Troubleshooting

- If `/api/text-analysis` fails, confirm the classifier answers `http://localhost:8000/health`, then check `CLASSIFIER_URL`.
- First Python startup can take time while Transformers loads/downloads the model.
- `npm run verify` is a legacy script: it still requires an `.env` file with `HF_TOKEN` and refers to a missing `.env.example`. Those checks do not reflect current text-analysis requirements.
- `npm test` runs `test-api.js`; without an audio path, it checks only the Node health endpoint. Supplying an audio file exercises `/api/full-analysis`, which currently returns `503`.

## Safety and data handling

This app is an experimental text classifier, not clinical software. It has no authentication, permissive CORS, and logs excerpts of submitted text in Node and Python. The browser voice feature's transcript is sent to the API and classifier. Do not use sensitive or identifiable data or deploy this setup for real mental health screening without a full privacy, clinical, and security review.

