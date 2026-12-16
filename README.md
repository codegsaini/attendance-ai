# 🎥 Attendance AI

A desktop app for AI-based attendance using live cameras. It shows camera feeds in real time with detected faces highlighted.

It works with [attendance-ai-backend](https://github.com/codegsaini/attendance-ai-backend), a Python (FastAPI + OpenCV) server that reads the cameras, runs face detection and streams the frames to this app over Socket.IO.

## ✨ Features

- **Live camera feeds** from USB cameras or network camera URLs
- **Face detection in real time:** faces are marked on each frame by the backend
- **Multiple cameras:** start and stop each stream on its own, or stop all at once
- **Error reporting:** the backend reports when a camera isn't found, has no video, or sends a corrupt frame
- **Desktop app:** packaged for Windows with Electron

## 🛠️ Tech stack

| Part | Tech |
|---|---|
| App | Electron, React 18, Vite, React Router, Sass |
| Real-time | Socket.IO client |
| Backend | Python, FastAPI, OpenCV, python-socketio, Docker ([attendance-ai-backend](https://github.com/codegsaini/attendance-ai-backend)) |

## 🚀 Run locally

1. Start the backend (it listens on port 7000). See [attendance-ai-backend](https://github.com/codegsaini/attendance-ai-backend).
2. Then run the app:

```bash
npm install
npm run dev
```

To build the Windows installer:

```bash
npm run build
```
