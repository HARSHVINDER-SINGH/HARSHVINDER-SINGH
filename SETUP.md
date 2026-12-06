# Harshvinder Singh — GitHub profile package

## Package contents

- `README.md` — cyber-themed, balanced Data + AI + GenAI + FDE profile README.
- `assets/profile-banner.png` — custom generated wide banner.
- `.github/workflows/snake.yml` — GitHub Actions workflow that generates light and dark contribution-snake SVGs and publishes them to the `output` branch.

## 1. Create the profile repository

Create a **public** GitHub repository whose name exactly matches your GitHub username. For example, if your username is `harshvinder`, the repository must be `harshvinder`.

Upload `README.md` and the `assets` folder to its root.

## 2. Set your username

In `README.md`, replace every `YOUR_USERNAME` with your exact GitHub username. Also replace every `REPO_LINK` placeholder in the project table with the real repository URL. Remove rows for projects that are not yet published.

## 3. Enable the contribution snake

Copy `.github/workflows/snake.yml` into the same profile repository, preserving the folder structure.

Then:
1. Open the repository's **Settings → Actions → General**.
2. Under **Workflow permissions**, select **Read and write permissions** and save.
3. Open **Actions** and enable workflows if GitHub asks.
4. Run **Generate contribution snake** using **Run workflow**.
5. Wait for the workflow to complete. It creates or updates the `output` branch.
6. The README references the generated files at:
   `https://raw.githubusercontent.com/USERNAME/USERNAME/output/github-contribution-grid-snake.svg`
7. If the workflow fails because the `output` branch is protected, adjust that branch's rules or use an unprotected output branch.

The workflow also runs daily. GitHub Actions may delay scheduled workflows; manual dispatch is available.

## 4. Preview and maintain

- Check the README on your GitHub profile after pushing.
- Confirm that the banner loads from `assets/profile-banner.png`.
- Confirm the contribution snake appears after the first successful workflow run.
- GitHub stats cards are served by third-party services; they can occasionally be rate-limited or unavailable.
- Keep project claims accurate. Distinguish implemented work from prototypes, research concepts and items currently being learned.
- For the strongest portfolio, each featured repository should have a clear problem statement, architecture, setup instructions, screenshots, sample data and results.

## 5. Suggested repository presentation

Pin six strongest, implemented repositories:
1. One end-to-end GenAI / RAG application
2. One AI/ML project with evaluation metrics
3. One data engineering pipeline
4. One Power BI analytics project
5. One full-stack/API integration project
6. One research implementation or reproducibility repository

## Notes

This package does not create or publish GitHub repositories automatically. Upload the files to your profile repository and run the workflow from GitHub.
