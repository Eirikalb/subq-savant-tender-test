# SubQ Savant on real tenders

A short test report: can a long-context model read a whole Norwegian construction tender package in one shot, and
find what matters?

**Open the page:** the GitHub Pages link for this repository (Settings → Pages), or `index.html`.

It has a 5.5-minute narrated video (with captions and chapters), the score table for planted conflicts
(SubQ Savant in one shot, with and without an added sentence asking for every inconsistency; SubQ Savant as a
coding agent in OpenCode; and Claude Sonnet and Claude Haiku working as agents), the recommendation, and a
results desk where every model citation opens on the real tender page with the quoted words highlighted.

Tender documents are public procurement documents from Statens vegvesen and Lom kommune (EU-Supply, downloaded
without a login). The one-shot calls on the 1.5M-token package ran three times each; every other configuration ran
once. Costs are list price times measured tokens. Updated 8 December 2026 with the agent and prompt-tweak runs; the
video was made before them.
