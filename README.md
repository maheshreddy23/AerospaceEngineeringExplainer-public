# AerospaceEngineeringExplainer-public

Public files for the Aerospace Engineering Explainer channel, served with GitHub Pages:

- `/` homepage, `/privacy/`, `/terms/` (needed for the YouTube API audit)
- `/latest/` today's Shorts (the Instagram bio link). ClipBot writes `latest/shorts.json` after each post.

Code lives in the private repo. Nothing secret goes here.

## Public runner (added 13 Dec 2026)

`.github/workflows/` holds copies of the private repo's automation (poster, ClipBot build, narration,
Close Calls builder, queue, comments, stills). A public repo gets free GitHub Actions minutes, so the
heavy jobs run here. Each job checks out the private repo with the `PRIVATE_REPO_TOKEN` secret and
writes its results back there; no code or data is stored in this repo. Workflow logs here are public,
so nothing secret is printed.

Secrets to add in this repo (Settings > Secrets and variables > Actions):
`PRIVATE_REPO_TOKEN` (fine-grained token: Contents read and write on the private repo),
`YT_CLIENT_ID`, `YT_CLIENT_SECRET`, `YT_REFRESH_TOKEN`, `IG_ACCESS_TOKEN`, `IG_USER_ID`, `KAGGLE_API_TOKEN`.

Builds start on their own: `private-watch.yml` runs every 20 minutes and dispatches
`clipbot-build.yml`, `tts.yml` or `originals-build.yml` when the private repo has new commits in
`clipbot/build/`, `studio/voice/kaggle/` or `shorts/originals/`. `originals-build.yml` also runs on its
own schedule (12:47 and 20:47 IST). The private repo's own copies are dispatch-only since 14 Dec 2026.
