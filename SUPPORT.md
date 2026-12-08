# Support

Doppelgang-Car is a personal project by [Humza Butt](https://github.com/Hum2a).

## Where to look first

- Setup, environment variables, and the API: [README](README.md)
- How to contribute: [CONTRIBUTING.md](CONTRIBUTING.md)
- Vulnerabilities: [SECURITY.md](SECURITY.md) (private report, not a public issue)

## Questions and bugs

Open a [bug report or feature request](https://github.com/Hum2a/Doppelgang-Car/issues/new/choose). Include the command you ran, the Node and Python versions, and whether the failure is in the browser or in the Flask log. Remove API keys and personal photos before you paste anything.

## The public website

The frontend is deployed at [https://doppelgang-car.vercel.app](https://doppelgang-car.vercel.app). Matching only works when that build’s `VITE_API_URL` points at a running Flask API. If the page loads and “Find My Car” fails, the frontend is up and the API it was built against is not reachable. Running both halves locally, as the README describes, is the reliable way to try the full flow.

There is no paid support plan and no guaranteed response time.
