# Contributing to Doppelgang-Car

Thanks for helping improve Doppelgang-Car. The project is maintained by [Humza Butt](https://github.com/Hum2a).

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Search [open issues](https://github.com/Hum2a/Doppelgang-Car/issues) so you do not duplicate work.
- For security problems, follow [SECURITY.md](SECURITY.md) and do not file a public issue.

## Local setup

Prerequisites and commands are in the [README](README.md#getting-started). In short:

1. Fork the repository and clone your fork.
2. Create a branch from `master`.
3. Install the frontend with `npm install` inside `client/`.
4. Create a virtual environment in `server/`, install `requirements.txt`, and add a `server/.env` from [`.env.example`](server/.env.example). Never commit that file.

The first DeepFace run downloads model weights. Give the backend a few minutes and a photo that clearly shows one face.

## What to change

- Keep pull requests focused. A matching tweak and a README fix can be separate changes.
- Match the style already in the file you touch. Frontend files use 2-space indentation; Python uses 4.
- Do not commit `.env` files, API keys, `server/uploads/` photos, virtual environments, or `node_modules/`.
- If setup, environment variables, or the API response change, update the README in the same pull request.

## Pull requests

1. Run the frontend with `npm run dev` and, if you changed the API, exercise `POST /process-photo` with a local image.
2. Open a pull request against `master` using the pull request template.
3. Describe what changed and how you checked it.

Humza reviews pull requests. There is no separate CI workflow in this repository yet, so a short test note in the pull request is especially useful.
