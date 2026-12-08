# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately to the maintainer, [Humza Butt](https://github.com/Hum2a), through [GitHub security advisories](https://github.com/Hum2a/Doppelgang-Car/security/advisories/new).

Do not open a public issue, and do not include live API keys, photos of real people, or the contents of a `.env` file in the report. Describe the impact and, if you can, a safe way to reproduce it.

## Supported versions

Only the code on the default branch (`master`) is maintained. There are no versioned releases.

## Handling secrets and photos

- `API_KEY` and `UNSPLASH_ACCESS_KEY` belong in environment variables or a local `server/.env` file. That file is gitignored.
- Uploaded images are written under `server/uploads/` on the machine running Flask. The app does not delete them after analysis. Treat that directory as private data and do not commit it.
- Facial analysis runs in-process with DeepFace. The photo itself is not sent to API Ninjas or Unsplash; those services only receive the matched make, model, and year (and, for Unsplash, a text search).

## Things to know before you deploy

`python app.py` starts Flask with `debug=True` and open CORS. That is convenient locally and is a poor fit for a public server. Put a production WSGI server in front of the app, turn debug off in your own deployment, and restrict which sites may call the API.
