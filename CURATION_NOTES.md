# Curation notes

## Source and scope

- Source: `2026_Chinthani_Survey_Paper (5).pdf`, supplied draft, 41 pages. All 108 bibliography entries are represented in `data/papers.json` and `REFERENCES.md`.
- Main categories and paper memberships use the draft's Tables 1-5 and section text. The README and section map retain only the first two levels of the survey headings; detailed source assignments are preserved in the `source_sections` field of the paper dictionary. Some contextual citations appear in several categories; the section map is not a claim of exclusive membership.
- Figure 2 is cropped directly from page 6 of the supplied PDF and rendered as a high-resolution PNG. No figure text or colors were changed. The full draft PDF is deliberately not included in the repository.
- The two VLA-Corrector papers (Pan et al. and C. Song et al.), Sentinel (Agia et al.) and Sentinel-VLA (W. Li et al.) have distinct dictionary IDs.
- The figure labels Pan et al.'s VLA-Corrector under textual guidance, while Section 4.1.1 and Table 4 identify C. Song et al.'s stage-aware method. The README follows the table and prose for that category and preserves the original figure unchanged.
- Bibliography years and abbreviated author lists follow the draft. Some published or preprint records use different years (e.g., SAFE, FIPER, Sentinel). No publication metadata was silently substituted.

## Link provenance

- The publication links are derived exclusively from the survey bibliography: arXiv identifiers are converted to arXiv abstract URLs, and the RepairVLA OpenReview URL is retained. All other references are listed without a paper URL; no search or externally sourced publication links are used.
- Existing GitHub and project links from the earlier curation are retained separately. Their provenance is recorded in `link_source` in the paper dictionary. These links are not presented as links taken from the survey bibliography, and they have not been reverified in this revision.
- No external research paper PDFs or third-party code repositories are bundled. This is a curated reference repository, not a reproduction of the reviewed methods.

## Release status

The survey is not yet published. The author team has authorized release of the companion repository, as confirmed by the requester. The manuscript PDF is not included, and no publication URL or DOI is asserted. The MIT copyright holder remains provisional until the repository owner confirms the appropriate wording.
