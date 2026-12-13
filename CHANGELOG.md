# Changelog

Historical entries below record the project's earlier intended features. They do not all describe current behavior. In the currently inspected source:

- Browser clients use Web Speech API and send text to `/api/text-analysis`.
- `/api/full-analysis` is present but currently returns 503 because the Whisper service is a disabled stub.
- Risk labels are heuristic code, not clinically validated assessments.
- Setup/verification documentation has been corrected to remove obsolete Hugging Face token requirements.

See [README.md](README.md) for current behavior and limitations.


