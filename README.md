# Memo Transcriber

A web app for iPhone that transcribes long recordings (Voice Memos, MP3, WAV, video) with Google Gemini.

1. **Shrinks the audio on the phone.** ffmpeg (WebAssembly) reads the file in place and converts it to 16 kHz mono MP3 at 48 kbps (about 21 MB per hour), boosting quiet voices. A multi-GB recording never has to be uploaded.
2. **Cuts at natural pauses** into parts of about 10 minutes.
3. **Transcribes each part with Gemini.** Speaker labels are carried from part to part. Output is Traditional Chinese (Taiwan) with English kept as spoken, in a clean or word-for-word style.
4. **Saves progress on the phone** (IndexedDB), so a job can resume after Safari reloads.

Everything runs in the browser. The only network calls go to jsdelivr (ffmpeg and OpenCC libraries) and to the Gemini API, using the user's own key stored in `localStorage`.

## Use on iPhone

Open the GitHub Pages URL in Safari, tap Share → **Add to Home Screen**, then open it from the home screen. Paste a Gemini API key from <https://aistudio.google.com/apikey> in Settings.
