# SocialAI — Image and Video Sharing with AI Image Generation

SocialAI is a full-stack social media web app. Users can sign up, post images and videos, search posts by keyword or by user, and **generate images from text prompts with OpenAI DALL·E 3**.

## Demo

<img src="docs/demo.gif" width="300" alt="Demo">

Sign up, log in, and generate an image from a text prompt (shown on mobile, 2x speed). ▶ [Watch the full demo video](docs/demo.mp4)

## Features

- **Authentication**: sign up and sign in; protected API routes use **JWT** (HS256) middleware.
- **Posts**: upload an image or video with a caption. Media files go to **Google Cloud Storage**; post metadata goes to **Elasticsearch**.
- **Search**: full-text keyword search on captions (Elasticsearch `match` query) and search by user (`term` query).
- **AI image generation**: type a prompt on the landing page and generate a 1024×1024 image with DALL·E 3.
- **Gallery UI**: responsive photo album with a lightbox viewer, plus separate image and video tabs.

## Architecture

```
React (MUI + Ant Design)
   │  /signup /signin /upload /search   (JWT in Authorization header)
   ▼
Go backend (gorilla/mux)  ── deployed on Google App Engine (flexible)
   ├── Elasticsearch  → user and post documents, search
   └── Google Cloud Storage → uploaded image/video files
```

Backend layout: `handler/` (HTTP routes, JWT) → `service/` (business logic) → `backend/` (Elasticsearch and GCS clients) → `model/`.

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React 18, React Router, Material UI, Ant Design, react-photo-album, OpenAI JS SDK |
| Backend | Go, gorilla/mux, JWT middleware |
| Data and cloud | Elasticsearch 7, Google Cloud Storage, Google App Engine |

## Run Locally

The cloud deployment has been shut down. To run it yourself you need:

- an Elasticsearch 7 instance (e.g. `docker run -p 9200:9200 -e discovery.type=single-node elasticsearch:7.17.0`)
- a Google Cloud Storage bucket and credentials (`gcloud auth application-default login`)
- an OpenAI API key for image generation

1. Update `backend/constants/constants.go` with your Elasticsearch URL and credentials and your GCS bucket name.
2. Start the backend:
   ```bash
   cd backend
   go run main.go
   ```
3. Point `BASE_URL` in `frontend/src/constants.js` to your backend (e.g. `http://localhost:8080`), then start the frontend:
   ```bash
   cd frontend
   npm install
   echo "REACT_APP_OPENAI_KEY=your_openai_key" > .env
   npm start
   ```

## Known Limitations

- The OpenAI key is used in the browser for simplicity. In production, image generation should go through the backend so the key is never exposed.
- Configuration values are hard-coded in `constants.go` and should move to environment variables.
