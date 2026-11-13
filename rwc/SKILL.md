---
name: rwc
description: Related work check. Use ONLY when the user explicitly invokes the /rwc slash command; never trigger automatically from context.
---

# rwc — Related Work Check

Audits `sections/related_work.tex` against `references.bib` and the local PDFs in `./papers`.

Only run this skill when the user types `/rwc`. Do not run it on your own initiative.

## Inputs

- `sections/related_work.tex`: the related work section to check
- `references.bib`: the bibliography
- `./papers/`: local PDFs of papers the user can access, possibly organized into subdirectories

If any of these is missing, say which one and stop.

## Procedure

1. **Collect citations.** Parse `sections/related_work.tex` for every citation command (`\cite`, `\citep`, `\citet`, `\citeauthor`, `\citeyear`, `\nocite`, and so on, including multi-key citations like `\cite{a,b}`). For each key, note the sentence or claim it supports and which subsection it appears in.
2. **Collect bib entries.** Parse `references.bib` for every entry key, title, authors, year, and venue (or arXiv ID).
3. **Map PDFs.** List every PDF under `./papers` recursively. Match each one to a bib entry by reading its title and authors from the first page, not just by filename.
4. **Check each cited paper.** For every citation key that has a local PDF:
   - **Right paper?** Confirm that the cited paper is the one the sentence means to cite, based on what the sentence says.
   - **Accurate description?** Read the **whole** PDF (every page, including the method, experiments, appendix, and limitations), not just the abstract. Then check that every claim the sentence makes about the paper (what it proposes, its method, results, numbers, scope, limitations) is supported by the paper. Flag claims that are wrong, overstated, imprecise, or attributed to the wrong paper. For each problem, cite the page or section of the PDF.

   For every citation key that has **no** local PDF, verify the description from public sources instead:
   - **Find the paper's own public pages** with web search and fetch. Use only pages that show the paper's own text: the venue or proceedings page (ACL Anthology, CVF Open Access, PMLR, NeurIPS/ICML/ICLR proceedings), OpenReview, the arXiv abstract page, the publisher's abstract or preview page (ACM DL, IEEE Xplore, Springer, ScienceDirect, and so on), and any freely viewable full text or preview pages. If a full-text PDF or HTML version is publicly viewable, read all of it as you would a local PDF.
   - **Don't use secondary sources.** Never verify against other papers that cite it, surveys, blog posts, news, or summaries written by anyone other than the authors.
   - **Check each claim** against what those pages show. Mark each claim as *supported*, *contradicted*, or *not verifiable from the public portion* (for example, a specific number or method detail that the abstract doesn't mention). Never pass a claim just because nothing contradicts it.
   - **Record the sources:** the URL of each page you used and what it showed (abstract only, preview pages, or full text).
5. **Check the PDF version.** Compare each local PDF against its bib entry: title, author list, year, and venue. Flag mismatches. Examples: the PDF is an arXiv preprint while the bib cites the conference or journal version (or the other way round), an older arXiv version with different content, or a different paper altogether.
6. **Check the subdirectory.** Infer the organizing scheme of `./papers` from its subdirectory names and the files already in them (for example, by topic, matching the related-work subsections, or by venue or year). Flag PDFs whose location doesn't fit that scheme given the paper's content and where it is cited, and suggest the right subdirectory. If the scheme is ambiguous, say what you assumed.

## Output

Report these sections, in this order. Write "None" for any empty section.

**0. Description and citation issues.** For each problem from step 4: the citation key, the quoted sentence from `related_work.tex`, what's wrong, what the paper actually says (with page or section), and a suggested rewrite.

**1. Cited but not in `./papers`.** Citation keys used in `related_work.tex` with no matching local PDF. For each: the title, the public source URLs you used and what they showed (abstract only, preview, or full text), each claim from the sentence marked *supported*, *contradicted*, or *not verifiable from the public portion*, and a suggested rewrite for any contradicted claim. If no public page could be found, say so and recommend getting the PDF.

**2. In `references.bib` but not cited.** Bib keys that are never cited in `related_work.tex`. If other `.tex` files in `sections/` exist, note which of these keys are cited elsewhere in the paper, so the user doesn't delete entries that are in use.

**3. Incorrect local PDF version.** For each entry: the bib key, the PDF path, what the bib says, what the PDF is, and what to download instead.

**4. PDF in the wrong subdirectory.** For each entry: the bib key, the current path, the suggested path, and a one-line reason.

End with a single summary line giving the count for each section.

## Notes

- Don't modify any files. This is a read-only audit unless the user asks for fixes afterwards.
- When a long PDF's text extraction fails or is garbled, rasterize those pages and read them visually rather than skipping them.
- For many papers, work through them one at a time and keep notes, so nothing gets skipped.
