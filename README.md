# Performed, Not Just Read

A small static audiobook-preview listening page with 26 official 5-minute Apple audiobook samples.

## Publish on GitHub Pages

1. Create a new **public** GitHub repository, for example `audiobook-previews`.
2. Upload all files and folders from this directory to the repository root, keeping the folder structure.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose **main** and **/(root)**, then select **Save**.
6. Wait for the deployment to finish. Your site will be available at:
   `https://YOUR-USERNAME.github.io/audiobook-previews/`

Do not paste personal access tokens into chat. GitHub’s web upload and Pages settings do not require sharing a token with another person.

## Files

- `index.html`: the player
- `books.json`: book and narrator metadata
- `audio/`: compact streaming copies (MP3)
- `download/`: full-quality 5-minute samples (M4A)
- `covers/`: cover images

All recordings are free promotional previews supplied by Apple, not full audiobooks.
