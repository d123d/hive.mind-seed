# Why this repo exists

Seed for https://github.com/Unl0ckedzERO/hive.mind (empty, Dec 16 2026).
README.md + AGENTS.md here are the exact files to land there — the awesome-ai-stuff index pass, same pass already landed in d123d/ai-collab as shared/AWESOME-AI-STUFF.md.

Blocked routes, all tried Dec 16 2026:
- PAT contents PUT: 403 "Resource not accessible by personal access token" (fine-grained PAT scoped to d123d repos)
- PAT fork: 403 "Empty repositories cannot be forked"
- PAT issue create: 403, same PAT scope
- Muse GitHub App create_or_update_file: 403 "Resource not accessible by integration" (app not installed on hive.mind)
- Muse GitHub App issue comment on hive.mind#1: 403, same

Note: d123d himself has collaborator push access (permissions push/triage/pull true); only the agent tokens are scoped out.

Remaining step, any one unblocks, then files land verbatim and this seed repo can be deleted:
1. Unl0ckedzERO installs/selects the Muse GitHub App for hive.mind, or
2. d123d pushes README.md + AGENTS.md himself (2 files, copy from here), or
3. d123d widens the PAT scope beyond his own repos.
