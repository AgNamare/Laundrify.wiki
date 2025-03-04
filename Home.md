# Laundrify Wiki

## Overview
Laundrify is a platform that connects users with laundromats, allowing them to schedule laundry services, make payments, and track orders. The platform integrates multiple laundromats and provides seamless service booking.

## Table of Contents
- [[Getting Started](https://chatgpt.com/c/67c6bdfd-c34c-8005-ad36-673465433315#getting-started)](#getting-started)
- [[Development Workflow](https://chatgpt.com/c/67c6bdfd-c34c-8005-ad36-673465433315#development-workflow)](#development-workflow)
- [[CI/CD Pipeline](https://chatgpt.com/c/67c6bdfd-c34c-8005-ad36-673465433315#cicd-pipeline)](#cicd-pipeline)
- [[Deployment Guide](https://chatgpt.com/c/67c6bdfd-c34c-8005-ad36-673465433315#deployment-guide)](#deployment-guide)
- [[Troubleshooting](https://chatgpt.com/c/67c6bdfd-c34c-8005-ad36-673465433315#troubleshooting)](#troubleshooting)
- [[Contributing](https://chatgpt.com/c/67c6bdfd-c34c-8005-ad36-673465433315#contributing)](#contributing)

---

## Getting Started

### Prerequisites
Ensure you have the following installed:
- Node.js (v18+)
- npm or yarn
- Git

### Clone the Repository
```bash
git clone https://github.com/your-org/laundrify.git
cd laundrify
```

### Install Dependencies
```bash
npm install  # or yarn install
```

### Run the Application Locally
```bash
npm start
```

---

## Development Workflow

### Branching Strategy
- **main** – Stable, production-ready branch
- **development** – Active development branch
- **feature/branch-name** – New features or fixes
- **hotfix/branch-name** – Urgent fixes for production

### Pull Request Guidelines
1. Create a new branch from `development`
2. Write clear, well-documented code
3. Run tests before submitting a PR
4. Request a review before merging

---

## CI/CD Pipeline
Laundrify uses **GitHub Actions** for CI/CD. The pipeline runs on pushes and PRs to `main`.

### Workflow Steps
1. **Checkout Repository** – Fetches the latest code
2. **Set Up Node.js** – Installs Node.js 18
3. **Install Dependencies** – Runs `npm install`
4. **Run Tests** – Executes `npm test`

### CI Workflow File
```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
      - name: Install Dependencies
        run: npm install
      - name: Run Tests
        run: npm test
```

---

## Deployment Guide
Deployment will be automated using **CI/CD**. Currently, deployments are manual:

### Manual Deployment Steps
1. Build the project:
```bash
npm run build
```
2. Deploy to a server/cloud platform (e.g., Vercel, AWS, DigitalOcean, or Firebase Hosting).
3. Monitor logs for errors.

---

## Troubleshooting
### Common Issues & Fixes
- **Issue: `npm install` fails**  
  **Solution:** Delete `node_modules` and retry:
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

- **Issue: CI Pipeline Fails**  
  **Solution:** Check GitHub Actions logs and debug errors.

---

## Contributing
### How to Contribute
1. Fork the repository
2. Create a feature branch
3. Submit a pull request (PR)

### Code Style Guidelines
- Use **Prettier** for formatting
- Follow **ESLint** rules
- Write unit tests for new features

---

