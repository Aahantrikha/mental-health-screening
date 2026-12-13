# Quick start

This prototype has two services: a Node.js API on port 3000 and a Python DistilBERT classifier on port 8000. Install/start them separately. The first model startup may download model files from Hugging Face.

> The result is not a diagnosis or clinically validated risk assessment. The API and classifier log excerpts of submitted text; do not send real personal or sensitive information.

## 1. Install Python dependencies

`requirements.txt` currently omits FastAPI and Uvicorn even though `classifier_server.py` imports them:

```sh
python -m pip install -r requirements.txt
python -m pip install fastapi uvicorn
```

## 2. Start the classifier

```sh
python classifier_server.py
```

## 3. Start the Node API

In another terminal, from the repository root:

```sh
npm install
npm start
```

## 4. Open the interface

- Status page: http://localhost:3000/
- Voice/text client: http://localhost:3000/realtime-client.html
- Hybrid text/voice client: http://localhost:3000/perfect-client.html

The browser clients use Web Speech API for microphone input and submit the resulting transcript to `/api/text-analysis`. Text can also be typed directly. Browser support and transcription privacy vary.

The uploaded audio endpoint `/api/full-analysis` is currently disabled: the Whisper service implementation always reports unavailable and the route returns `503`. Use the browser clients or text endpoint for the current flow.

See [SETUP.md](SETUP.md) for environment options and [README.md](README.md) for limitations and API behavior.

