# Contributing

Corrections and additions to the VLA failure-handling paper list are welcome.

1. Add a single record to `data/papers.json` using a unique, descriptive ID. Include the title, authors, year, full reference, and the paper URL if known. For papers from the survey, use the URL or arXiv identifier given in the bibliography; otherwise use `null`. Do not guess repository URLs. For new work not present in the original survey, set `reference_page` to `null` and identify the source in `paper_link_source`.
2. Add that ID to the relevant `papers` arrays in `data/sections.json`, using only the first two levels of survey headings. If the work belongs to multiple categories, reuse the same ID. Update the paper's `sections` array to match. Named datasets and benchmarks can use the `resources` array instead.
3. Run `python scripts/build_readme.py` to regenerate `README.md` and `REFERENCES.md`.
4. Run `python scripts/build_readme.py --check` to check the dictionary and generated files.
5. Open a pull request describing the addition or correction. Include a primary source for new links and explain the category assignment.

The JSON files are the source of truth. Edit `data/readme_header.md` for changes to the introductory content, citation, and badges. The script uses the Python standard library only (Python 3.9+).

Do not upload third-party PDFs, code, datasets, or figures without the appropriate permissions.
