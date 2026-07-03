# Wedding Planner

A web-based platform built with **Angular** that helps couples plan and manage their wedding. Users can track tasks, manage guest lists, assign vendors, and monitor budgets through a clean and interactive interface.

This version contains only the frontend and it's not integrated with the backend.

**Live demo:** https://mpetkovska27.github.io/Weddding-App/

## Features

- Role-based access (bride, groom, event planner, guest/admin)
- Guest list management
- Task manager for wedding planning to-dos
- Vendor tracking
- Budget tracker
- Wedding details overview

## Tech stack

- [Angular](https://angular.dev/) 20
- Angular Material
- Bootstrap 5

## Getting started

```bash
npm install
npm start
```

The app will be available at `http://localhost:4200/`.

## Build

```bash
npm run build
```

Build artifacts are output to `dist/wedding-app/`.

## Deployment

The app is automatically built and deployed to GitHub Pages via GitHub Actions on every push to `main` (see [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)).
