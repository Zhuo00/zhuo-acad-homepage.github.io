# Editing research stories

The public site serves static HTML. Each homepage card in `profile.js` under `interests` links to a story. When changing a card, update the version on the `profile.js` script in `index.html` so readers receive the new copy.

- Edit the food waste story in `research.html` and the master's story in `fluoroquinolone-research.html`.
- Keep chapter IDs stable for existing links. Update the navigation, status, paper reference, sidebar and homepage card together when a study is published.
- Shared navigation and theme behavior live in `research.js`. Layout and colors live in `research.css` and `monochrome.css`. The old interactive material in `research-content.js` is archived and is not loaded by either page.

## Food waste hydrolysate for microalgae cultivation

- Chapter 02 (`#first-study`) covers [Study 01](https://doi.org/10.1016/j.cej.2025.172420), the starch model and extracellular hydrolysis. GH15 is a candidate mechanism.
- Chapter 03 cites an independent study on formic acid. It is separate from Zhuo Li's two papers.
- Chapter 04 (`#second-study`) covers [Study 02](https://doi.org/10.1016/j.biortech.2026.136433), published online in 2026. The reference follows the journal pre-proof. Check the journal record for the final volume and year when available.
- The figure summarizes section 3.3 and Fig. 3A. Values are endpoint biomass concentrations in mg/L. The single-dose series ends on day 8 and both pulse-fed series on day 10. Keep the visible values and CSS bar values in sync. Lipid yields refer to substrate mass, with separate comparisons for maltose (section 3.1) and starch hydrolysate (section 3.5).

Selected publications are maintained separately. See `PUBLICATIONS-EDITING.md` for the owner's image and highlight preferences.
