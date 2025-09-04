# dbt CI/CD Pipeline with Code Quality Checks

This repository demonstrates a complete CI/CD pipeline for a dbt project using GitHub Actions, featuring automated code quality checks and testing.

## 🚀 CI/CD Pipeline Overview

The CI/CD pipeline automatically runs on:
- **Pushes** to `dev` and `feature/*` branches
- **Pull requests** to `main` and `dev` branches

### Pipeline Jobs

The pipeline consists of five sequential jobs defined in `.github/workflows/dbt-ci-pipeline.yml`:

1. **`setup-and-validate`** - Checks out code, detects file changes, and sets up the Python environment
2. **`pre-commit-hooks`** - Runs pre-commit hooks on changed files to ensure code quality and consistency
3. **`prettier-check`** - Validates YAML file formatting using Prettier
4. **`dbt-run-and-test`** - Executes `dbt build` to build and test dbt models in a temporary schema (automatically cleaned up)
5. **`summary`** - Provides a comprehensive pipeline summary with job statuses and artifact links

## ⚙️ Configuration

### Required GitHub Secrets

Set up these secrets in your GitHub repository settings (**Settings** → **Secrets and variables** → **Actions**):

| Secret Name | Description | Example |
|-------------|-------------|---------|
| `DBT_HOST` | Your Databricks workspace URL | `https://your-workspace.cloud.databricks.com` |
| `DBT_HTTP_PATH` | HTTP path to your SQL warehouse | `/sql/1.0/warehouses/your-warehouse-id` |
| `DBT_TOKEN` | Your Databricks personal access token | `dapi...` |

> 💡 **Tip**: You can find example values in the `.env.example` file in this repository.

## 🛠️ Local Development Setup

### Prerequisites

- Python 3.8+
- Node.js 16+
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/alwyndsouza/dbt-ci-cd.git
cd dbt-ci-cd
```

### 2. Install Dependencies

#### Python Dependencies

We recommend using a virtual environment:

```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

#### Node.js Dependencies

```bash
npm install
```

### 3. Set Up Pre-commit Hooks

Install pre-commit hooks to automatically enforce code quality standards:

```bash
pre-commit install
```

This installs hooks defined in `.pre-commit-config.yaml` that will run automatically on every commit.

## 🧪 Running Quality Checks Locally

### Run All Pre-commit Hooks

```bash
# Run on all files
pre-commit run --all-files

# Run on staged files only
pre-commit run
```

### YAML Formatting

#### Check formatting:
```bash
npm run format:check:dbt
```

#### Auto-fix formatting:
```bash
npm run format:dbt
```

## 📋 Troubleshooting

### Common Issues

- **Permission denied errors**: Ensure your Databricks token has the necessary permissions
- **Pre-commit hook failures**: Run `pre-commit clean` and `pre-commit install` to refresh hooks
- **Node.js dependency issues**: Try deleting `node_modules` and running `npm install` again
- **Python dependency issues**: Ensure your virtual environment is activated and dependencies are installed correctly

