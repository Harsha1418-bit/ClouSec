# ClouSec | AWS security dashboard

ClouSec brings AWS inventory and configuration findings into a React dashboard. A Flask API handles incoming events, runs resource checks and stores findings in MongoDB. The project includes checks for EC2 security groups, S3 buckets and IAM roles.

## Run locally

Use an isolated AWS test account you are authorized to monitor. Configure a local AWS profile with read-only access and a default region. Start a test MongoDB instance. The application creates indexes in the database named `clousec_prod`, so use a separate test instance.

From the project root in a Python virtual environment run

```sh
python -m pip install -r requirements.txt
cp .env.example .env
python -m backend.app
```

PowerShell users can copy the file with `Copy-Item .env.example .env`. Check [API health](http://localhost:5000/health). In a second terminal with Node.js and npm installed, run

```sh
cd frontend
npm ci
npm run dev
```

Open [the dashboard](http://localhost:5173). The dashboard requests inventory, open findings and aggregate counts from the local API.

## Scope

The `POST /event` route expects AWS events. Event delivery requires separate setup. An empty dashboard does not establish that an account is secure. Keep the API local because the demo lacks authentication. Never commit AWS credentials or a private MongoDB URI.

## Credit

Built by [R Shruthi Yadav](https://linkedin.com/in/rshruthiyadav)
