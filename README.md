# Romantic New Year Surprise

A small Flask project. The uploaded MP4's audio track has been extracted to `static/song.mp3`.

## Run locally
1. Install Python 3.10+.
2. In this folder run:
   ```bash
   pip install -r requirements.txt
   python app.py
   ```
3. Open http://127.0.0.1:5000
4. Tap the heart/envelope. The letter opens and the song starts.

## Publish as a shareable link
Deploy this folder to a Python hosting service that supports Flask (for example Render).
Use build command: `pip install -r requirements.txt`
Use start command: `gunicorn app:app` (add `gunicorn` to requirements.txt if your host needs it).
The song is included locally, so no external audio URL is needed.

Note: browsers require a user gesture before audio playback. Here, tapping the letter is that gesture.
