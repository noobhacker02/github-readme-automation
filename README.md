# GitHub Profile README Auto-Update

<div align="center">
<img src="https://github.com/noobhacker02/github-readme-automation/blob/main/repo_automate.gif" alt="Demo of the automated featured projects section" width="100%">

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
</div>

A Python script and GitHub Actions workflow that keep a "Featured Projects" section of a GitHub profile README up to date. It lists your repositories that carry certain topics, as image cards with description, stars and language.

This is the code behind the profile of [noobhacker02](https://github.com/noobhacker02): it updates the README in the profile repo [`noobhacker02/noobhacker02`](https://github.com/noobhacker02/noobhacker02).

![Resulting profile README](github-readme-automation.png)

## How it works

1. A GitHub Action runs `update_projects.py` once a day (cron `0 0 * * *`, UTC). You can also run it manually (`workflow_dispatch`), and it runs on pushes to `main` that change `scripts/update_projects.py`.
2. The script calls the GitHub API (`/users/<username>/repos`, up to 100 repos) and keeps repos whose topics include any of `TARGET_TAGS` (currently `rag`, `lln`, `showcase`, `ai`, `T`).
3. Matches are sorted by stars, then by last update.
4. For each repo it uses `<RepoName>.png` from that repo's `main` branch as the card image if it exists; otherwise it falls back to the GitHub OpenGraph preview image.
5. It builds an HTML card per repo (title, image, matching topic badges, description, stars, language, link) plus a "Last updated" timestamp.
6. It replaces everything between `<!--START_PROJECTS_LIST-->` and `<!--END_PROJECTS_LIST-->` in `README.md`.
7. The workflow commits `README.md` as `github-actions[bot]` if it changed, retrying the push up to 5 times with a pull between attempts.

## Repository contents

| Path | Purpose |
|---|---|
| `Code-folder/update_projects.py` | Fetches repos, filters by topic, renders cards, rewrites the README |
| `Code-folder/update-readme.yml` | GitHub Actions workflow (schedule, manual, on script push) |
| `Code-folder/requirements.txt` | Dependency: `requests==2.31.0` |
| `repo_automate.gif`, `repo_automate.mp4`, `github-readme-automation.png` | Demo media |
| `LICENSE` | MIT |

`Code-folder/` is just where the files are stored here. In your profile repo they must live at the paths shown below.

## Setup

1. In your profile repo (`<username>/<username>`) create this layout:
   ```
   .github/workflows/update-readme.yml   <- Code-folder/update-readme.yml
   scripts/update_projects.py            <- Code-folder/update_projects.py
   requirements.txt                      <- Code-folder/requirements.txt
   README.md
   ```
2. Add the two marker comments to `README.md` where the section should appear:
   ```markdown
   <!--START_PROJECTS_LIST-->
   <!--END_PROJECTS_LIST-->
   ```
3. In `scripts/update_projects.py`, change `GITHUB_USERNAME` (it is set to `noobhacker02`) and `TARGET_TAGS` to your own.
4. In the profile repo go to **Settings > Actions > General > Workflow permissions** and choose **Read and write permissions**.
5. Add one of your target topics to each repo you want shown (repo page, gear icon next to "About", Topics).
6. Run the workflow from the **Actions** tab (**Update README with Projects**, then **Run workflow**) or wait for the daily run.

Optional: add a `<RepoName>.png` to the root of a repo's `main` branch to use a custom card image.

### Run locally

```bash
pip install -r requirements.txt
export GITHUB_TOKEN=<optional personal access token>   # raises the API rate limit
python update_projects.py   # run from the folder whose README.md contains the markers
```

The script reads and writes `README.md` in the current directory.

## Configuration

| Name | Where | Notes |
|---|---|---|
| `GITHUB_TOKEN` | environment variable | In Actions this is the built-in `secrets.GITHUB_TOKEN`; optional locally |
| `GITHUB_USERNAME` | constant in script | Account whose repos are listed |
| `TARGET_TAGS` | constant in script | Topics that select repos |
| `cron` | workflow file | Change the schedule, for example `0 */6 * * *` for every 6 hours |

## License

MIT, see [LICENSE](LICENSE).
