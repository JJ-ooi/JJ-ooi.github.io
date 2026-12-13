# Ooi Jia Jet – Engineering E-portfolio

Personal engineering e-portfolio: profile, experience, final year project (adaptive braking rollator), qualifications, SWOT analysis and Programme Outcome attainment.

The whole site is one page, `index.html`, plus the project video in `media/`. It needs no build step.

## Put it online with GitHub Pages (about 5 minutes, no code)

1. **Create the repository.** Sign in to GitHub, click **+** (top right), then **New repository**.
   - Name it exactly `YOUR-USERNAME.github.io` (replace with your GitHub username, all lowercase).
   - Set it to **Public** and tick **Add a README file**, then click **Create repository**.
2. **Upload the files.** In the new repository, click **Add file**, then **Upload files**.
   - Drag in `index.html`, `.nojekyll` and the whole `media` folder (keep the folder, so the video stays at `media/rollator-video.mp4`).
   - If `.nojekyll` doesn't show in your file browser, it is a hidden file; the site still works without it.
   - Click **Commit changes**. The video is about 20 MB, and the browser upload limit is 25 MB per file, so it fits.
3. **Turn on Pages.** Go to **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**, then click **Save**.
4. **Open your site.** After a minute or two it is live at `https://YOUR-USERNAME.github.io`. Anyone can open it; no account or sign-in is needed.

## Updating the site later

The **Edit portfolio** button only works on the Claude version of this page. To update the GitHub site:

1. Make your changes on the Claude page and press **Publish changes**.
2. Ask Claude in the same chat for a new GitHub export.
3. In the repository, upload the new `index.html` (and any new files in `media/`). GitHub replaces the old file; click **Commit changes**.

## Notes

- Everything in a public repository can be seen by anyone, including the phone number and email shown on the page.
- Pictures are stored inside `index.html`. Videos are separate files in `media/`; each must be under 25 MB to upload through the browser (100 MB hard limit).
