# Flowers — ASCII animation website

This folder contains a browser version of your Python/OpenCV/Tkinter ASCII animation.

## Preview on your computer
1. Keep `index.html` and `flowers.mp4.mp4` in the same folder.
2. Open `index.html` in a modern browser.
3. If your browser blocks local video playback, run a local server from this folder:
   - Windows: open PowerShell in this folder and run `py -m http.server 8000`
   - Then visit `http://localhost:8000`

## Publish a shareable link with GitHub Pages
1. Sign in to GitHub and create a **new public repository** (for example `flowers-ascii`).
2. Upload both `index.html` and `flowers.mp4.mp4` to the repository's top level.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then save.
6. Wait a minute or two. GitHub will show your public website URL in the Pages section.

Send that URL to your friend. The page is just the black background and the animated ASCII output.

Note: The video is included in this project folder. Do not upload only the HTML file; the MP4 must be beside it in the repository.
