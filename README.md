# Calculator CI/CD with GitHub Actions

A simple Experiment 8 sample project for testing and static code analysis.

## Project files

- `calculator.py` — calculator functions
- `test_calculator.py` — automated tests using pytest
- `requirements.txt` — Python tools used in this project
- `.github/workflows/ci.yml` — GitHub Actions CI workflow

## Run locally (Windows / VS Code terminal)

1. Open this folder in VS Code.
2. Create and activate a virtual environment (optional):

   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Run tests and analysis:

   ```bash
   pytest --cov=calculator --cov-report=term-missing
   flake8 calculator.py test_calculator.py
   pylint calculator.py
   bandit -r calculator.py
   ```

## Upload to GitHub

Create a GitHub repository named `calculator-ci`, then run these commands
from this project folder (replace the URL with your repository URL):

```bash
git init
git add .
git commit -m "First commit"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Open the repository on GitHub and select **Actions**. The workflow runs
automatically when you push to the `main` branch or create a pull request.

A green check mark means the workflow completed successfully. If a check
fails, open the workflow run and read the error log.
