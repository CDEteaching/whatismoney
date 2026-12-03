# What Is Money? Open e-learning course - CDE, University of Bern

An open, self-paced course on heterodox monetary theory and the politics of monetary design, by the [Centre for Development and Environment (CDE)](https://www.cde.unibe.ch/). The same site serves as the backbone of a blended spring course with four in-person sessions.

**Online course:** https://cdeteaching.github.io/whatismoney/ (once published)

## Structure

| Path | Content |
|---|---|
| `index.qmd` | Welcome page, two ways to use the course, learning outcomes |
| `01_...` to `07_...` | Self-paced chapters. `N_chapter.qmd` is the chapter page and includes one `N-M_*.qmd` file per section |
| `0N_.../quiz/*.Rmd` | Quiz items (R/exams format), rendered per section with `exams2forms` |
| `0N_.../images/` | Figures per chapter |
| `spring/` | Spring course: overview, session plans 1 to 4, hand-ins and final assignment |
| `references.bib`, `references.qmd` | Bibliography (cite with `@key`) and the rendered reference list |

Every section ends with **Check your understanding** (quiz) and **Reflect** (open questions). Hand-ins H1 to H5 sit in sections 1.3, 2.7, 4.2, 5.4, and 6.4.

## Rendering

Built with Quarto (book) and knitr. Requires R with the packages `exams` and `exams2forms`. Render from RStudio with **Render Book**, or with `quarto render` in the repo folder; output goes to `docs/` for GitHub Pages.

To add a quiz item, copy an existing `.Rmd` in the chapter's `quiz/` folder and add it to the `exams2forms(...)` call at the end of the section file. Paths are relative to the chapter folder.

## Open items before publishing

- [ ] Image rights: `government-debt-world.png` (Visual Capitalist), `loan-creates-deposit.png` and `bank-money-types.png` (translated from Bäuerle et al. 2026), `functions-of-money.png` (source? also typo "Funtions")
- [ ] Speaker consent for the learning-event clips (2.5, 5.4)
- [x] Learning-event clips embedded from Tobira: Swiss debt brake (now 2.5), Zambia climate finance and development bank (5.4) (2026-11-28)
- [x] *Finding the Money* clips embedded as YouTube start/end iframes in 1.2 (2), 2.1, 2.3, 2.6 (2) (2026-11-27; 2.6 was 2.5 before the debt brake section was added)
- [x] Kelton TED talk clips embedded in 2.3 (1) and 2.4 (2) (2026-11-27)
- [ ] arte video embedded in 1.2 (2026-11-28) via `arte.tv/embeds/en/123428-002-A`: check it plays after rendering, confirm callout title matches the episode topic, note the arte availability end date
- [x] Missing citations in 3.1 fixed and its references added to `references.qmd` (2026-11-28); Pettifor p. 46 and Minsky quote page still to check against the books
- [x] All references moved to `references.bib` (keys = Zotero Better BibTeX keys), cited with `@key`, `bibliography:` set in `_quarto.yml`, `references.qmd` uses `#refs` + `nocite: @*` (2026-11-28). Quiz `.Rmd` files keep plain-text citations. Still to check: see comments in `references.bib`; Friedman 1956 quote in 1.3 left uncited (quote is from Friedman 1963/1970)
- [x] Section 3.2: three currency types as an overview card grid (styles in `theme.scss`, `scss:rules` section) linking to detail subsections with the same four steps each (2026-12-03); check look after rendering; in dark mode (darkly, without theme.scss) the cards fall back to plain text
- [x] Class currency experiment added (2026-12-03): `spring/class-currency.qmd` (runs Sessions 1 to 4, Tax Day at start of Session 4), session plans 1 to 4, overview, final assignment reflection, thought experiment + quiz q2-6c in 2.6. Adapted from Wilson (2025, Money on the Left), which has no licence: ask Money on the Left / B. Wilson before publishing. Amounts (20 units per member, 5 units per hour, issue about 1.5x the tax) are our own proposal
- [ ] Section 5.3: Bern example (Bidi) and Wesley Marshall's green dollar
- [ ] Spring course: ECTS, dates, room, ILIAS link, guest for Session 4
- [ ] Trading Floor facilitator PDF: check whether it may be shared, then link it in 6.1 and Session 1
- [x] Em-dashes in the text replaced (32 in 13 files, 2026-11-28)
- [x] New section 2.5 "The Swiss Debt Brake Up Close" based on Morgan et al. (2026 working paper): rule mechanics, depoliticisation, sectoral balances, distribution, 2027 relief programme; old 2.5/2.6 renumbered to 2.6/2.7 incl. quiz files; Lerner callout in 2.3, sovereignty index in 2.7, H2 and Session 2 updated (2026-12-03)
- [ ] Morgan et al. (2026) is an unpublished working paper: ask the authors before citing publicly, update the reference once published
- [ ] New references (Morgan et al. 2026, Assa & Morgan 2025, Assa et al. dataset, Lerner 1943, Jessop 2014, Buchanan & Wagner 1977, Guajardo et al. 2014) not yet in Zotero; check keys against Better BibTeX once added
- [ ] `sectoral-balances-ch.png` (CDE chart, own work) has a source note crediting only "Assa & Morgan"; the dataset has four authors: fix in `charts/sectoral_balances_ch/bar_chart.py` and re-render

## License

Unless otherwise indicated, all materials are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Chapter 6 adapts the Trading Floor game by Matthew Slater and Sybille Saint Girons (CC BY-NC 4.0).
