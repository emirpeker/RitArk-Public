# RitArk

RitArk is a social music app built as a team project at Marmara University. Find a track through the Spotify catalog, share it in the feed, or send it to a friend and continue the conversation in chat.

- Follow friends and browse their posts or a feed ranked by engagement and recency.
- Share tracks, like posts, comment, and get notifications about interactions.
- Send tracks and text messages. See unread conversations and track daily song exchanges.
- Optionally connect a Spotify account. Track links open in Spotify.

The mobile and web interfaces use React Native and Expo. The backend uses FastAPI, PostgreSQL, and Alembic.

## Team

- [Emir Peker](https://github.com/emirpeker)
- [Talha Yıldız](https://github.com/talhayilldizz)
- [İbrahim Erdem Topcu](https://github.com/erd6mtopcu0)

The commit history carries the team's original authorship.

## Run locally

Requires Docker with Compose and Node.js 24.

1. Copy the sample configuration files.

   ```sh
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env
   ```

2. In `backend/.env`, set a local `SECRET_KEY` of at least 32 characters. For Spotify catalog search, use the client ID and secret from your own Spotify developer app. Keep the client secret on the backend. For optional Spotify account linking, register `http://127.0.0.1:8000/spotify/callback` in the Spotify dashboard and set a Fernet key in `SPOTIFY_TOKEN_ENCRYPTION_KEY`. Set a separate Fernet key in `MESSAGE_ENCRYPTION_KEY` to enable text messages.

   ```sh
   docker compose build backend
   docker compose run --rm --no-deps backend python -c 'import secrets; print(secrets.token_urlsafe(48))'
   docker compose run --rm --no-deps backend python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'
   ```

   Run the second key-generation command twice if you enable both options. For avatar uploads, configure your own Supabase project and storage bucket. The other flows run without that integration.

3. Start the backend and apply migrations.

   ```sh
   docker compose up -d
   docker compose exec backend alembic upgrade head
   ```

4. In `frontend/.env` set `EXPO_PUBLIC_API_URL=http://127.0.0.1:8000` for a web or iOS simulator session. The example value works from the Android emulator. Install dependencies and launch the app.

   ```sh
   cd frontend
   npm ci
   npm run web
   ```

The API listens on `http://127.0.0.1:8000`. The database container uses development defaults and binds to loopback. This repository is a portfolio release with local setup. Spotify catalog search uses each developer's own credentials. The public release omits AI-generated music profiles and does not request Spotify listening history.

[Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
