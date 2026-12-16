# Si Chengyou - portfolio and online CV

A static, self-contained portfolio site. No build step and no external dependencies.

## Files

- `index.html` - home page (about, skills, projects, privacy and contact)
- `cv.html` - online CV (printable; links to the PDF)
- `projects/project-robot2.html` - ProjectRobot2 case study
- `styles.css` - shared styling
- `assets/` - CV PDF and project figures

## Publish with GitHub Pages

Option A - root site (recommended):

1. Create a new public GitHub repository named `Issac-cloud.github.io`.
2. Upload the **contents** of this folder to the repository root (not the folder itself).
3. In Settings > Pages, choose `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Wait for the Actions/Pages build, then open <https://issac-cloud.github.io/>.

Option B - use an existing Pages repository:

1. Open your existing repository with Pages enabled (for example `cs25chengyousi`).
2. Replace the files at its root with the contents of this folder.
3. Open <https://issac-cloud.github.io/cs25chengyousi/>.

The site uses relative links, so it works at either URL. If you use Option B, update the
URL in the CDP report and the CV contact line from `issac-cloud.github.io` to the full
path.

## Demo video link

The Bilibili demo is linked from `index.html` and `projects/project-robot2.html` as
<https://b23.tv/5oaONZh>. If you re-upload the video or change the link, update both files
and push again.
