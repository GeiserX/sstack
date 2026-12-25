# Changelog

## Unreleased

- `grow-my-repo` puts search first: the words people type, the repository description, page titles and the pages that are missing. Listings come after that, inside a time budget, because 254 measured attempts showed no reliable gain. A question about growth now ends in a plan, and nothing is sent before the owner agrees.
- `github-video-embed` no longer exports your GitHub session cookies by default. It asks you to drag the video into a GitHub comment or release editor and paste back the attachment URL. The cookie upload runs only after you say yes to a warning that those cookies give full access to your account.
- `test-as-user` checks the sandbox before the planner describes it. CLI and docs walkers get a browser. Blockers are planted on the destination as well as the link. The skill says how to start a blinded walker that cannot hang or lose its transcript. The scorer no longer flags a shell that only writes the walker's log, and it now flags a visit to a URL taken from a hidden element. One merge pass reads every kept finding before the fixes start.
- New skill: `readable` makes text written for another person clear on the first read. It cuts AI writing tropes, rebuilds the sentences at 80% of ASD-STE100 and keeps every fact and link. The skills that write for other people now run their text through it. For English text it runs `scripts/check.py`, which fails on dashes, semicolons, long sentences, stock words and phrases, bold labels and Title Case headings.
- New skill: `tidy-repo` sweeps an established repo without changing what it does, refreshes the living docs and leaves guards that keep it clean.
- New skill: `test-as-user` uses the running product as new, advanced, self-hosting and agent users would, on every surface it has. A separate scorer reads each walk for shortcuts, a verifier checks each finding, and fixes stop at what makes an existing job doable. Every fix is walked again, and the product repo keeps the results in `docs/user-journeys.md`.

## 1.1.0 (2026-11-07)

- Renamed from `agent-skills` to `sstack` (sergio stack). GitHub redirects the old repository URLs; the documentation site moved to https://geiserx.github.io/sstack/.
- Installable as a Claude Code plugin: `/plugin marketplace add GeiserX/sstack`, then `/plugin install sstack@sstack`. Plugin skills are namespaced, as in `/sstack:file-pr`.
- `scripts/install.sh` links the skills (and with `--hooks` the sergio-loop runtime) in one command, replacing the installer that was pasted into the docs. It now also links `sergio_loop_registration.py`, which the SessionStart hook imports.
- New skills: `full-loop` (sergio-loop to done, then refine-loop) and `github-video-embed` (videos that play inline on GitHub).
- `file-pr` no longer requests reviewers and keeps provenance in one References section.
- `eli5`, `help-decide`, `docs-loop` and `refine-loop` trigger on the user rather than one named person.
- The runtime's default accounts folder is now `~/.config/sstack/accounts` (`SERGIO_LOOP_ACCOUNTS_DIR` still overrides it). Point it at your accounts folder, or set the variable, before upgrading.
- The validator checks that every skill has a README row and that the plugin and marketplace versions match.

## 1.0.0

- First tagged release as `agent-skills`.
