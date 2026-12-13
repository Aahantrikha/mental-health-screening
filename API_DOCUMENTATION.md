# API reference

Base Node API: `http://localhost:3000` by default. Start `npm start` and the Python classifier (`python classifier_server.py`) in separate terminals. `CLASSIFIER_URL` defaults to `http://localhost:8000/predict`; `PORT` defaults to `3000`.

This prototype is not a diagnostic system. It has no authentication and logs excerpts of submitted text. Do not send sensitive personal information.

## `GET /health`

Returns Node process status, timestamp, and the configured classifier URL. It does not test the Python model connection.

## `POST /api/text-analysis`

Content type: `application/json`.

```json
{"text":"I have been feeling anxious"}
```

Empty or whitespace text returns HTTP 400. Otherwise the Node service posts the text to `CLASSIFIER_URL` and responds with:

- `text`: submitted text
- `prediction`: model labels and scores from the Python classifier
- `riskLevel`: rule-generated `High`, `Moderate`, `Low`, or `Unknown`
- `report`: generated text report and recommendations
- `chartData`: sorted labels and score percentages
- `metadata`: text length, timestamp, and source (`direct-text`)

Risk thresholds in `utils/riskAnalysis.js` are a prototype heuristic, not calibrated or clinically validated values. Scores and labels are not diagnoses.

## `POST /api/full-analysis`

Content type: `multipart/form-data`, with one `audio` file field. The route buffers one file up to 25 MB in memory. Current `services/whisperService.js` always throws an unavailable error, so this endpoint currently returns HTTP 503 with links to the browser clients and text endpoint. No transcript or classifier result is produced through this route in the current implementation.

## Python classifier API

Default base URL: `http://localhost:8000`.

- `GET /` — service/model information
- `GET /health` — model load state
- `POST /predict` — accepts `{"text":"..."}` and returns a list of `{label, score}` objects
- `GET /docs` — FastAPI generated docs

The classifier service currently enables permissive CORS. The main app's `GET /health` only reports configuration and does not proxy the Python health endpoint.

## Error handling

Invalid text/audio inputs return 400. Missing/unavailable classifier and upload transcription failures are passed through the Express error handler or explicitly returned as 503. Exact error bodies may vary by error path.

