# Engineering portfolio

Static site: no build step. Open `index.html` in a browser to preview.

## Folders
- `index.html` home page (heading, name, summary, about, experience, projects)
- `projects/` one page per project (copy `project-1.html` to add more)
- `css/style.css` all styling (colors are at the top)
- `images/` your photos

## Put it on GitHub Pages
1. Create a new repository on GitHub. For a personal site, name it `your-username.github.io`.
2. Upload everything in this folder so `index.html` is at the top level of the repository.
3. Go to Settings, then Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. After a minute your site is live at `https://your-username.github.io/` (or `.../repo-name/` for other repository names).

## Add a project
1. Copy `projects/project-1.html` to `projects/project-4.html` and edit the text.
2. Copy one `<a class="card">` block in `index.html`, change its `href` to `projects/project-4.html`, and edit the text.
3. Update the "Previous/Next project" links at the bottom of neighboring project pages.
