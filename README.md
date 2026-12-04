# spotify-autolike
I got tired of tapping the like button through an entire playlist, so this pulls every track from one playlist and likes them in order. The top of the playlist ends up at the top of your Liked Songs.
**Heads up:** it wipes your existing Liked Songs before it starts. That's the only way to get the order right, so anything already in your library is gone after a run. Don't point it at an account you care about without thinking that through.
## Setup
1. Create an app on the [Spotify dashboard](https://developer.spotify.com/dashboard) and add `http://127.0.0.1:8888/callback` as a redirect URI.
2. Copy `.env.example` to `.env` and fill in the values. The playlist ID is the bit after `/playlist/` in the share link.
3. Install the two deps and run it:
```sh
pip install -r requirements.txt
python spotify-autolike.py
```
The first run opens a browser to log in. The token is cached in `.spotify_cache`, so it's a one-time thing.
## Notes
- It sleeps 0.8s between writes and walks the playlist bottom-up, so a 100-track playlist takes a couple of minutes.
- If you start seeing 429s, bump the sleep in the script. That's the only knob that matters.
