# Open Source Threat Hunting Report: fake GitHub repos and infostealers

TLP:CLEAR. Draft v0.1, December 2026. All data comes from public sources, and no malware samples are included.

## Run locally
The page loads `data/*.json`, so serve it over HTTP:

    python -m http.server 8000

Then open http://localhost:8000.

## Publish with GitHub Pages
1. Create a repo and push these files to the `main` branch.
2. Go to Settings, then Pages, set the source to "Deploy from a branch", and pick `main` and `/ (root)`.
3. Your report goes live at `https://<username>.github.io/<repo>/`.

## Layout
- `index.html`: the report site (charts use Chart.js from cdnjs)
- `data/campaign.json`: timeline, scale figures, infection chain
- `data/iocs.json`: indicators (defanged), with confidence and source
- `data/attack.json`: MITRE ATT&CK mapping
- `detections/`: add Sigma, YARA and hunting queries here
- `scripts/`: add IOC collection scripts here (never commit API keys)

## To do
- Replace the TODO rows in `data/iocs.json` with validated hashes and IPs
- Swap secondary coverage for the primary Socket, JFrog and Upstar reports
- Validate the "inferred" ATT&CK rows in a sandbox
- Write the executive summary and detections
