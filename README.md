# French practice app

A small, self-contained French practice app. The application is in `index.html`; no build step or dependencies are required.

## Upload to GitHub Pages

1. Unzip the downloaded archive.
2. In your GitHub repository, upload `index.html` and this `README.md` to the root of the branch you want to publish, then commit the files.
3. Open the repository's **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select that branch and the **/(root)** folder, and save.
4. Open the Pages URL shown in Settings once deployment has finished.

The app also runs by opening `index.html` directly in a browser. Each round contains ten years, with at least three examples each from the 70s, 80s and 90s. The app uses French forms such as *soixante-dix* and *quatre-vingt-dix*.

The year-listening activity uses a French Google voice only if the browser reports one as available. Availability varies by browser, device and connection; no voice files are bundled. If it is unavailable, the written hint can be read aloud by a parent. Completed full exercises save the number of plays and best percentage in local browser storage on that device. Repeating mistakes does not change these statistics. Clearing browser data removes the saved progress. The app uses no analytics.
