# Arabic AI Video Studio

An Arabic, right-to-left Flutter interface paired with a FastAPI backend for planning video projects and demonstrating local media workflows.

## Project scope

- Flutter screens for text-to-video, image-to-video, video edits, montage, project history, and settings.
- FastAPI routes for authentication, projects, generation jobs, media analysis, editing, and export.
- A prompt-planning layer that structures Arabic requests into scene and production notes.
- Local JSON storage and file-based media processing for development.

This is a local prototype. Its default video engine uses a mock workflow; the repository does not include or train a generative video model and does not claim real AI video generation, production deployment, or measured model results. Connect a separately licensed model or service only after configuring and reviewing it yourself.

## Run the backend

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000/docs` for the local API documentation and `http://127.0.0.1:8000/health` for the health endpoint.

## Run Flutter

```powershell
flutter pub get
flutter run -d windows --dart-define=API_BASE_URL=http://127.0.0.1:8000
```

For an Android emulator, use `http://10.0.2.2:8000` as the API base URL. The default app flow does not require Firebase.

## Optional Firebase setup

The public source contains a configuration template only. To enable Firebase, create and configure your own Firebase project, then supply `USE_FIREBASE=true` and the client option values through local Dart defines or a locally generated FlutterFire options file. Never commit service-account credentials, private keys, or production user data. Backend Firebase mode remains disabled until explicitly configured.

## Data and local files

Uploaded media, generated outputs, local databases, QA screenshots, logs, and project-specific Firebase settings are excluded from this repository. The backend writes local files when you run it. Keep real user media and credentials outside the repository and do not expose the development server to a public network without a separate security review.

## Verification and licensing

No build or automated-test result is claimed for this portfolio release. No license file is supplied.

## Source archive

Download the complete Flutter and FastAPI source package: [arabic-ai-video-studio.zip](./arabic-ai-video-studio.zip).
