# STATUS — pless.github.io

Last updated: 2026-12-17

## Project snapshot
Static port of www2.seas.gwu.edu/~pless/ for GitHub Pages at https://pless.github.io. First version published 2026-10-28.

---

## Task: Port the GWU site   [active]
Tab/folder: Claude Code desktop; folder ~/projects/pless-webpage

- **Goal:** pless.github.io shows the content of the GWU site in the same style, and works on phones.
- **Now:** first version live at https://pless.github.io since 2026-10-28, from the public repo github.com/pless/pless.github.io (GitHub Pages, branch `main`, folder `/`). All 119 site files load there, and the publication views and student photos work. Later the same day: students added and moved at Robert's request, and 68 of the 80 broken links replaced by working copies (`notes/2026-10-28-dead-links.md`); the 3 links with no copy anywhere removed. Publications rebuilt from Robert's new `pubs/plessRefs.bib` (156 entries, uploaded on GitHub), with the link fixes applied to it again. A GitHub Action now runs the build when `pubs/plessRefs.bib` or `tools/` change on GitHub. On 2026-12-16 the home page's updates became just three new ones (the WACV 2027 contrail paper, the IGARSS 2026 paper, and Shrenik Borad's MS thesis defense of 2026-04-21); Robert had the six old updates and a short-lived "Current PhD Students" list removed. The WACV item has no link yet: no public copy exists. Both papers are also in `pubs/plessRefs.bib` now (`dutell2027pointing`, `borad2026things`), so the publications page has 158 entries. Their tags: both webcams, selected, geometry, ML; the IGARSS paper also ugrad (Nael Zuhour was a first-year student). On 2026-12-17 Robert's title became "Arnold Meltzer Professor of Computer Science" (sidebar of every page and the home page description). The same day every Google Scholar item of 2022 to 2026 got a link on the publications page: 8 entries got a `url`, and 11 new entries went in (169 entries now). The NBER and World Bank versions of the LLM-healthcare paper are one entry. Link rule: a free official copy (CVF, NeurIPS, AAAI), else arXiv, else the DOI. Robert then asked for tags on the 11 new entries. The rule: ML for papers that build or test models (LLMs too); social for papers about people, society or institutions; geometry for visual and geometric inference (3D, AR, camera geometry); webcams for the EGU contrail abstract, as on the other contrail papers. None got selected, and none got ugrad: the people page lists none of their co-authors as undergraduates. View counts now: selected 34, geometry 27, ML 56, social 23, ugrad 35. 12 other entries of 2021 to 2026 still have no tags (among them the 8 that only got a link), and 4 of 2019. GeoDIVE is listed as WACV 2027 "To appear" (its arXiv comment says accepted), with the arXiv link.
- **Next:** Robert reviews `notes/2026-10-28-port-review.md` (out-of-date text, typos) and `notes/2026-10-28-dead-links.md` (possible errors in the bib file).
- **Blockers:** none.
- **Key files:** tools/build.py, style.css, pubs/plessRefs.bib

---

## Task: LAS 2026 booth page   [done]
- **Now:** live at https://pless.github.io/las2026/ since 2026-12-08. It is a copy of the claude.ai artifact "Questioning image search · LAS 2026" (claude.ai/artifact/8fVJeRymEL1RkQjg49mD72), without the claude.ai wrapper script. Its data (`las2026/data/booth.json` and four `img-N.json` files, 277 pictures, about 14 MB) are in the repo, so the page needs no other site. The layout is the full-screen booth design; it does not scroll on phones.
- **Note:** a push with this much data timed out once (HTTP 408); `git -c http.postBuffer=157286400 push` worked.

---

## Parking lot
- Update the CV (`longCVbibtex.pdf` is from 2019) and the "join my group" text (it is about WashU).