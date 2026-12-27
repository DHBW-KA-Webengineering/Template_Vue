[![Build Frontend](https://github.com/DHBW-KA-Webengineering/Template_Vue/actions/workflows/build-frontend.yml/badge.svg)](https://github.com/DHBW-KA-Webengineering/Template_Vue/actions/workflows/build-frontend.yml)
[![Publish Frontend](https://github.com/DHBW-KA-Webengineering/Template_Vue/actions/workflows/publish-frontend.yml/badge.svg)](https://github.com/DHBW-KA-Webengineering/Template_Vue/actions/workflows/publish-frontend.yml)

# Template_Vue

This repository is a template with a working GitHub action for the build and GitHub pages.

## How to use this template

After creating a repo with this template, deploy works automatically with each push to github pages.

### Todo:

1. Enable GitHub Pages in your repository's Settings and set the source to GitHub Actions.
2. Adjust the path of the badges at the beginning of this README file so that they reference your own repository instead of the template.

You do not have to adapt any path to your repository name: the frontend is built with relative paths and uses hash mode routing (URLs like `/#/about`), so it works at any GitHub Pages URL.

## Structure

| Folder                 | Content                                                         |
| ---------------------- | --------------------------------------------------------------- |
| [`Frontend`](Frontend) | Vue application (TypeScript, Vue Router, Vite), first semester  |
| [`Backend`](Backend)   | Placeholder for the REST API (TypeScript), second semester      |
| `.github/workflows`    | Build and publish of the frontend, only triggered by `Frontend` |

Frontend and backend live in the same repository but are built independently. The workflows only react to changes in their own folder.

## Getting Started

```bash
cd Frontend
npm install
npm run dev
```

See [Frontend/README.md](Frontend/README.md) for all commands and [Backend/README.md](Backend/README.md) for how to add the backend.

## AI tools

[AGENTS.md](AGENTS.md) contains the rules of this project for AI coding tools (e.g. GitHub Copilot in VS Code reads it automatically). Read it yourself as well: it describes the technologies and conventions you are expected to follow and to be able to explain.
