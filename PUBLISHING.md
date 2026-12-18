# Publishing the repository on GitHub

## Before publication

- Suggested repository name: `Awesome-VLA-Failure-Handling`.
- Choose the repository owner (personal or institutional GitHub account). The requester has confirmed author permission to release the companion repository before the manuscript is published.
- Confirm the copyright holder in `LICENSE` with the authors/institution. The current text uses "The repository contributors" provisionally. The MIT license applies to original repository code and curation, not to linked works or the survey figure.
- Add the official survey paper URL to `data/readme_header.md` and replace the provisional BibTeX entry once the publication metadata is available. Do not publish an invented arXiv ID or DOI.
- Review `CURATION_NOTES.md` for link and draft-specific caveats.

## Upload without using Git

1. Extract the downloaded ZIP.
2. Go to https://github.com/new and choose the repository owner and name.
3. Choose Public if you want the companion repository visible before the survey is published (or Private if you prefer). Leave the README, license and .gitignore initialization options unchecked, because the ZIP already contains the files.
4. Create the repository, then choose **uploading an existing file** (or **Add file > Upload files**).
5. Open the extracted `Awesome-VLA-Failure-Handling` folder and drag its **contents**, including `assets`, `data`, and `scripts`, into the upload area. Do not upload the ZIP itself or put everything in an extra nested directory.
6. Commit the files to `main`. GitHub will automatically display `README.md` on the repository homepage. Check that the taxonomy, Quick Links, and paper tables render correctly.

## Upload with Git instead

Create an empty repository first, then open a terminal in the extracted folder:

```bash
git init
git add .
git commit -m "Initial VLA failure handling survey repository"
git branch -M main
git remote add origin https://github.com/YOUR-OWNER/Awesome-VLA-Failure-Handling.git
git push -u origin main
```

Replace `YOUR-OWNER` with your actual GitHub account or organization. GitHub may require you to authenticate before pushing.

## Suggested repository description

A curated collection of papers, datasets, and benchmarks for failure detection, diagnosis, and recovery in vision-language-action models.

Suggested topics: `vision-language-action`, `robotics`, `failure-detection`, `failure-diagnosis`, `failure-recovery`, `robot-learning`, `awesome-list`, `survey`.

No GitHub Pages setup is required for the README-based homepage, which matches the supplied example. After the repository is created, you can optionally add owner-specific stars, forks and last-commit badges to `data/readme_header.md` and regenerate the README.
