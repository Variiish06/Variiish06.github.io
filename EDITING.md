# Editing the site

Plain HTML and Bootstrap 4 from a CDN. There is no build step: edit a file, commit, and the site updates in a minute or two.

## Files
- `index.html`: the homepage
- `projects/*.html`: project write-ups
- `notes/index.html`: the list of monthly notes
- `notes/2026-12.html`: the December note, also the template for new months
- `css/styles.css`: styles
- `imgs/profile.jpg`: profile photo (512x512, shown as a circle). Hidden on the homepage for now.
- `pdfs/Venkata_Kuncham_Resume.pdf`: the resume the "resume" link opens

## Editing on github.com
Open a file, tap the pencil icon (Edit), make the change, then tap **Commit changes** and confirm. To add a file, open the folder and choose **Add file** then **Create new file**.

## Write a monthly note
1. Open `notes/2026-12.html` and tap the pencil icon.
2. Under each heading, replace the grey hint line with your text. Change `<p class="hint">hint text</p>` to `<p>your text</p>`. For a new paragraph, add another `<p>...</p>` line.
3. Delete any section you don't need: its `<h3>` line and the lines under it.
4. Commit changes.

## Start a new month
1. Open `notes/2026-12.html`, tap the copy icon (Copy raw file).
2. Open the `notes` folder, choose Add file then Create new file, and name it for the month, like `2027-01.html`.
3. Paste, then change the `<title>`, the `<h1>`, the date line and the text. Commit.
4. Open `notes/index.html`, edit it, and copy the line that starts with `<li>`. Paste the copy above it, then change the date, the file name and the title. Commit.

## Show the notes link on the homepage
1. Open `index.html` and edit it.
2. Find the line that starts with `<!-- notes link hidden`. Delete that line's opening `<!-- notes link hidden until the first post is written:` text, and delete the ` -->` at the end of the next line, so only the `notes` link line is left.
3. Commit.

## Show the profile photo again
1. Open `index.html` and edit it.
2. Find the line `<!-- profile photo hidden for now:`. Delete that line, and delete the ` -->` at the end of the `<img` line under it.
3. Commit. To use a new photo, upload it to `imgs` as `profile.jpg` first.

## Add a project
1. Open `index.html` and edit it.
2. Each project is one block that starts with `<div class="row project">` and ends with two `</div>` lines. Copy a whole block and paste it where you want the new project.
3. In the copy, change the title, the links (`href="..."`), the grey tech tag and the description. To drop the github link, delete from ` • <u>` to `</u>`.
4. Commit.

For a write-up page, copy `projects/payments.html` into a new file in `projects/`, change its text, and point the project's title link to it.

## Replace the resume
Open the `pdfs` folder, choose Add file then Upload files, and upload the new PDF with the same name, `Venkata_Kuncham_Resume.pdf`. Commit.

## If something looks broken
Open the repo's commit history, open the last commit to see what changed, and fix that line. Every earlier version stays in the history.
