# Appendix B — What I did not verify
- I did not run the app, the tests or a live session. Behaviour is read from code and docs.
- I read the large files (`MainViewModel.cs`, `PriceActionService.*`, `MainWindow.xaml`) at the level of structure, comments and key methods, not every line. Per-pattern rules for the ~15 PA methodologies, the full Reversal 8-vote definitions, the TripleGreen axis scoring, the scanner setup scoring and the Trade History filters should be extracted method by method when the relevant story is written. Treat this PRD's one-line descriptions of them as [I]-level.
- The equity guide's claims (cool-off timings, thresholds) are [D] and match the entities and services I saw, but were not traced end to end.
- Prompt files in `Prompts/` were not reviewed for content quality.
