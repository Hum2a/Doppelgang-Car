# Changelog

All notable changes to Doppelgang-Car are recorded here. The project has no git tags; dates follow the commit history on `master`. This file starts with the documentation pass that added the licence and community files.

## [Unreleased]

### Added

- MIT licence (`LICENSE`) with copyright held by Humza Butt.
- Contributor guide, code of conduct, security policy, support notes, issue forms, pull request template, code owners, and EditorConfig.
- README rewritten to match the current client and Flask API, including the real environment variable names.

## [2025-03-21]

### Added

- Deployment notes for hosting the API on a platform that sets `PORT`.
- `python-dotenv` so the backend reads `API_KEY`, `BASE_URL`, and `UNSPLASH_ACCESS_KEY` from the environment.

### Changed

- Flask binds to `0.0.0.0` and uses `PORT` when it is set (default `5000`).
- The Nuxt page calls the API at `VITE_API_URL`, falling back to `http://127.0.0.1:5000`.

## [2025-01-29]

### Added

- Dark upload page, about page, logo, and favicon. The in-app title is “Doppelgan-Car”.
- CPU TensorFlow (`tensorflow-cpu`, `tf-keras`) and a smaller image resize before DeepFace runs.
- Memory cleanup after facial analysis.

### Changed

- Car choice goes through the scored catalogue in `advanced_match_car`, then API Ninjas for specifications and Unsplash for a photo.
- Frontend and backend talk to each other through `POST /process-photo`.

## [2025-01-28]

### Added

- Initial Nuxt client and Flask server.
- Photo upload, DeepFace age / gender / emotion analysis, and a first car lookup.
- Python dependency list.
