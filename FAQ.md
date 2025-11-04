# FAQ – Spotify to YouTube Converter

This page answers frequently asked questions about using the **Spotify to YouTube Converter**.

---

## 1️⃣ Do I need a Spotify Premium account?

No, you do not need Spotify Premium. The script only uses the Spotify API to fetch song titles and playlists, not to play music.

---

## 2️⃣ Do I need a YouTube account?

Yes, a YouTube account is required if you want to upload videos or use OAuth features.  
- If you only want to download songs/videos, uploading is optional.

---

## 3️⃣ Can multiple people use the same API credentials?

No. Each user should create their own Spotify and YouTube credentials to avoid permission and authentication issues.

---

## 4️⃣ Why is a browser opening when I run the script?

The browser opens for **Google OAuth authentication** the first time the script runs.  
- After authorization, a `token.pkl` file is saved for future runs.

---

## 5️⃣ What if a song doesn’t download?

- Check spelling in `songs.txt`.  
- Try using `yt-dlp` instead of `youtube-dl`.  
- Ensure you have a stable internet connection.  

---

## 6️⃣ Can I add more songs after the initial run?

Yes, simply add new songs to `songs.txt` and run the script again. Only the new songs will be processed.

---

## 7️⃣ Is it safe to share this project?

- Yes, but **never share your `client_secret.json` or `token.pkl`**.  
- Only share the code and instructions without your personal credentials.

---

## 8️⃣ Which operating systems are supported?

- Windows, macOS, and Linux are supported as long as Python and required dependencies are installed.

---

## 9️⃣ Who can I contact for help?

If you encounter issues, check the **Troubleshooting** page first.  
- For more support, you can open an issue on the [GitHub repository](https://github.com/Andrews3dfactory/spotify-youtube-converter/issues).
