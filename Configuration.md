# Configuration

This page explains how to set up the Spotify to YouTube Converter so it can access both Spotify and YouTube APIs.  

---

## Spotify API Setup

1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/).  
2. Click **Create an App**.  
3. Copy your **Client ID** and **Client Secret**.  
4. Open `First/spotify_to_youtube.py` and add them:


`SPOTIFY_CLIENT_ID = "YourClientIDHere"`
`SPOTIFY_CLIENT_SECRET = "YourClientSecretHere"`

---

## YouTube (Google) API Setup

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).

2. Create a new project (e.g., `My YouTube Script`).

3. Go to APIs & Services → Library and enable YouTube Data API v3.

4. Go to APIs & Services → Credentials → Create Credentials → OAuth Client ID.

5. Select Desktop App as the application type.

6. Download the JSON file and rename it to `client_secret.json`.

7. Place `client_secret.json` in the First/ folder of the project.

---

## Song List

1. Create a `songs.txt` file in the `First/` folder.

1. List the names of the songs you want to process, one per line.

Example:

Shape of You - Ed Sheeran
Blinding Lights - The Weeknd
Levitating - Dua Lipa

---

## Important Notes

* Keep credentials private: Do not share `client_secret.json` or `token.pkl`.

* Each user must create their own credentials to safely run the script.

* OAuth will open a browser the first time the script runs to authorize access to your YouTube account.


---

## 3️⃣ How_to_Run.md

# How to Run the Script

This page explains how to run the **Spotify to YouTube Converter** once you have set up your API credentials.  

---

## 1️⃣ Install Dependencies

Open a terminal or command prompt in your project folder and run:


`pip install spotipy google-auth google-auth-oauthlib youtube-dl yt-dlp`


> These packages are required for Spotify API access, YouTube API authentication, and video downloading.

---

## 2️⃣ Run the Main Script

In the terminal, run:

`python First/spotify_to_youtube.py`

---

## 3️⃣ First-Time Authentication

* On the first run, a browser window will open.

* Sign in with your Google account and authorize the app to access YouTube.

* The script will create a token.pkl file in the First/ folder for future runs, so you won’t need to log in every time.

---

## 4️⃣ What Happens Next

* The script reads songs from songs.txt.

* Searches YouTube for the songs.

* Downloads the videos/audio using youtube-dl or yt-dlp.

* (Optional) Prepares videos for upload or organization on YouTube.

---

## 5️⃣ Tips

* Make sure client_secret.json and token.pkl are in the First/ folder.

* Avoid sharing your credentials publicly.

---