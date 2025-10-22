# Project Overview

This repository contains a simple web application (`index.html`), a Python script (`execute.py`) for data processing, and documentation, along with a Continuous Integration/Continuous Deployment (CI/CD) pipeline using GitHub Actions.

## Project Structure

- `index.html`: A single-file, responsive HTML application built with Tailwind CSS.
- `execute.py`: A Python script designed to process data.
- `data.xlsx`: The original Excel data file.
- `data.csv`: The converted CSV version of the data.
- `.github/workflows/ci.yml`: GitHub Actions workflow for linting, execution, and deployment.
- `result.json`: (Generated in CI) The output of `execute.py`.
- `README.md`: This file.
- `LICENSE`: The MIT License for this project.

## Local Setup and Running

To get this project running locally, follow these steps:

### Prerequisites

- Python 3.11+
- pip (Python package installer)
- Git

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd <repository_name>
    ```

2.  **Set up a Python virtual environment:**
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    ```

3.  **Install dependencies:**
    This project requires `pandas` (version 2.3 or newer) and `ruff` for linting.
    ```bash
    pip install pandas==2.3.0 ruff
    ```
    *(Note: `pandas==2.3.0` is specified as per the requirement. Adjust if a different specific version is needed.)*

### Data Preparation

The original `data.xlsx` file needs to be converted to `data.csv` for `execute.py` to process.

**Please Note:** The content of `execute.py` and `data.xlsx` were not provided with the request. Therefore, the following steps describe the *intended process* and assume the existence of these files with appropriate content. If these files were provided, `execute.py` would have been fixed for non-trivial errors and `data.xlsx` converted to `data.csv` and committed.

To convert `data.xlsx` to `data.csv`:

A simple Python script can perform this conversion:
```python
# Assuming a temporary script named convert_data.py
import pandas as pd
df = pd.read_excel('data.xlsx')
df.to_csv('data.csv', index=False)
```
After running this (e.g., `python convert_data.py`), `data.csv` would be generated.

### Running `execute.py`

Once `data.csv` is available, you can run the `execute.py` script:

```bash
python execute.py > result.json
```
This command will execute the Python script, process `data.csv` (as per the script's logic), and direct its standard output into `result.json`. This `result.json` file is typically a JSON representation of the processed data.

### Viewing the Web Application

Open `index.html` directly in your web browser:
```bash
open index.html # On macOS
xdg-open index.html # On Linux
start index.html # On Windows
```

## GitHub Actions CI/CD Workflow

A GitHub Actions workflow (`.github/workflows/ci.yml`) is configured to automate the project's testing and deployment.

**Workflow Description:**

-   **Trigger:** The workflow runs on every push to any branch.
-   **Environment:** Uses `ubuntu-latest` as the runner.
-   **Python Setup:** Sets up Python 3.11.
-   **Dependency Installation:** Installs `pandas==2.3.0` and `ruff`.
-   **Linting:**
    -   Runs `ruff check .` to enforce code style and catch common errors.
    -   `ruff format .` can be added for auto-formatting.
-   **Execution:**
    -   Converts `data.xlsx` to `data.csv` within the CI environment.
    -   Executes `python execute.py` and pipes its output to `result.json`.
-   **Deployment to GitHub Pages:**
    -   Publishes the `result.json` file as a GitHub Pages artifact, making it accessible via a public URL. This is done using the `actions/upload-pages-artifact` and `actions/deploy-pages` actions.

### `.github/workflows/ci.yml` Content (Illustrative)

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main # or your default branch

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    permissions:
      contents: write # Needed for actions/checkout v3
      pages: write    # Allow deployment to GitHub Pages
      id-token: write # Allow authentication for actions/deploy-pages

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pandas==2.3.0 ruff

      - name: Run Ruff Linter
        run: |
          ruff check .
          # ruff format . --check # Add this to check formatting

      - name: Convert data.xlsx to data.csv
        # This step assumes a simple python script is available or inlined
        run: |
          python -c "import pandas as pd; df = pd.read_excel('data.xlsx'); df.to_csv('data.csv', index=False)"

      - name: Execute script and generate result.json
        run: |
          python execute.py > result.json

      - name: Configure GitHub Pages
        uses: actions/configure-pages@v5

      - name: Upload result.json for Pages deployment
        uses: actions/upload-pages-artifact@v3
        with:
          path: 'result.json' # Path to the file to be deployed

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.
