# Troubleshooting

This page lists common issues when using the **Spotify to YouTube Converter** and how to fix them.

---

## 1️⃣ GitHub / Python Setup Issues

**Problem:** `git` or `python` command not recognized.  
**Solution:**  
- Make sure Git and Python are installed and added to your system PATH.  
- Check versions:  
  
  `git --version`
  `python --version`

---

## 2️⃣ Dependency Issues

**Problem**: Missing modules or import errors (`ModuleNotFoundError`).
**Solution**:

* Install required dependencies:

`pip install spotipy google-auth google-auth-oauthlib youtube-dl yt-dlp`

Make sure you are using the correct Python environment.

---

## 3️⃣ Spotify API Issues

**Problem**: Invalid Client ID/Secret or authentication fails.
**Solution**:

* Double-check your Client ID and Client Secret in `spotify_to_youtube.py`.

* Make sure your Spotify app is active in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/).

---

## 4️⃣ YouTube API Issues

**Problem**: OAuth or `client_secret.json` errors.
**Solution**:

* Make sure `client_secret.json` is in the `First/` folder.

* Ensure the credentials are for a Desktop App, not web or mobile.

* Delete `token.pkl` and re-run the script to re-authenticate if needed.

---

##5️⃣ Download Errors

**Problem**: Songs don’t download or are missing.
**Solution**:

* Check the song names in `songs.txt` for spelling or formatting issues.

* Try using `yt-dlp` instead of `youtube-dl` (both are supported).

* Ensure a stable internet connection.

---

## 6️⃣ Common Python Errors

**Problem**: `PermissionError` or file access issues.
**Solution**:

* Run your terminal or command prompt as administrator.

* Make sure no other program is using the same files (`token.pkl` or downloaded videos).

---

##7️⃣ Other Tips

* Keep your API credentials private.

* Run the script from the project root folder to avoid path issues.

* If all else fails, delete `token.pkl` and try again for a fresh authentication.