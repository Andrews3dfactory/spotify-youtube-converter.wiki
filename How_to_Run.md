# How to Run the Script

This guide explains how to run the **Spotify to YouTube Converter** once you have set up your API credentials.

---

## 1️⃣ Install Dependencies

Open a terminal or command prompt in your project folder and run:

`pip install spotipy google-auth google-auth-oauthlib youtube-dl yt-dlp`

> These packages are required for Spotify API access, YouTube API authentication, and video downloading.

***

## 2️⃣ Prepare Your Files

Make sure the following files are in the First/ folder:

* `spotify_to_youtube.py` – the main script

* `client_secret.json` – your Google API credentials

* `songs.txt` – list of songs to process (one song per line)

Example `songs.txt`:

Shape of You - Ed Sheeran
Blinding Lights - The Weeknd
Levitating - Dua Lipa

---

## 3️⃣ Run the Script

In the terminal, execute:

`python First/spotify_to_youtube.py`

---

## 4️⃣ First-Time Authentication

* A browser window will open on the first run.

* Sign in with your Google account and allow access to YouTube.

* The script will generate a `token.pkl` file in the `First/` folder to store your access token for future runs.

> You won’t need to log in again unless the token expires or is deleted.

---

## 5️⃣ What the Script Does

* Reads songs from `songs.txt.`

* Searches YouTube for the songs.

* Downloads videos/audio using `youtube-dl` or `yt-dlp`.

* (Optional) Prepares files for upload or organization on YouTube.

---

## 6️⃣ Tips

* Keep `client_secret.json` and `token.pkl` private.

* Make sure your songs are spelled correctly to improve YouTube search results.

* If a song fails to download, check your internet connection or try using `yt-dlp` instead of `youtube-dl`.