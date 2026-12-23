# İHA-NET • Emergency communication prototype

A hackathon prototype for sharing location and assistance requests over a temporary local network after an earthquake.

<p align="center">
  <img src="docs/assets/cover.jpg" width="780" alt="Concept illustration of temporary communications across a mountain town">
  <br><sub>AI-generated cover illustration</sub>
</p>

**Third place · Digital Earthquake Solutions Hackathon**

[Watch the demonstration](https://youtu.be/JWqFQJuuc9o) · [Interface screenshots](assets/) · [Web application](app.py)

## Demonstration workflow

1. A participant connects to the local network and opens the request form on a phone.
2. The participant selects a location and describes the assistance needed.
3. The dashboard displays incoming reports on a map. An operator can review suggested priorities and update the status of each request.

This educational prototype has no connection to emergency dispatch services. Use synthetic data in an isolated development environment. Priority labels are demonstration outputs and require human review.

## Run the web interface locally

The web interface can be explored separately from the telemetry and ground-station components. Start from the repository root in a Python virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export DEFAULT_ADMIN_PASSWORD='choose-a-local-password'
export DEFAULT_AFAD_PASSWORD='choose-another-password'
python -m flask --app app run --host 127.0.0.1 --port 1856
```

On Windows PowerShell, use `.venv/Scripts/Activate.ps1` for activation. Set the variables with `$env:DEFAULT_ADMIN_PASSWORD='...'`. The demo operator and administrator accounts are created only when their passwords are set. `SECRET_KEY` is optional and is generated at startup when missing. Check [configuration](config.py) before starting. Keep the development server on loopback and use local test accounts. Do not expose the bundled development settings to the internet.

| Page | Route | Purpose |
| --- | --- | --- |
| Home | `/` | Select a role |
| Assistance form | `/depremzede.html` | Enter a sample request |
| Sign-in | `/login.html` | Access the operator or administrator view |
| Operator map | `/afad.html` | Review requests after sign-in |
| Administration | `/admin_panel.html` | Manage demonstration accounts |

## Repository guide

- [Flask application](app.py) and [templates](templates/) handle the web interface and request records.
- [Priority classifier](ai_prioritizer.py) provides suggested labels for the demonstration.
- [Ground station](yer_kontrol.py) and [telemetry service](mavlink_sunucu.py) support the integrated prototype. The [Windows launcher](start_system.bat) starts several processes and assumes the original development environment.
- [Screenshots](assets/) preserve the original Turkish interface.

## Usage

Developed for education and disaster management demonstrations. Contact the [maintainer](https://github.com/guldasahmet) about commercial use.
