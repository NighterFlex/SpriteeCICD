# Spritee - Group 9 CI/CD Project

Group 9's cloud computing semester project: build a CI/CD pipeline for the Spritee pixel-art website, with AWS ECS as the original deployment target. For a no-budget demonstration, this repository also includes an optional Render deployment path.

Team: Imama Zubair (124), Zain (157), Haleema Yasir (158).

## Run and test locally

The website is static HTML, CSS, and JavaScript. Node.js is only needed for the automated JavaScript tests.

```powershell
npm ci
npm test
python -m unittest discover -s tests -v
```

To preview the site without Docker:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000`. Stop the server with Ctrl+C.

To build and run the container, start Docker Desktop first:

```powershell
docker build --build-arg BUILD_COMMIT=local -t spritee:local .
docker run --rm -p 8080:80 spritee:local
```

Open `http://localhost:8080`; the homepage footer should show `Build: local`.

## Project documents

- [Architecture blueprint](ARCHITECTURE.md)
- [Project report and AWS setup checklist](PROJECT_REPORT.md)
- [Deployment and infrastructure runbook](RUNBOOK.md)

The AWS infrastructure and live deployment are not created by these local commands. Follow the [runbook](RUNBOOK.md) and coordinate resource names, region, permissions, and budget with the group before provisioning AWS resources.

## Working as a team

1. Clone the shared GitHub repository and create a branch for each task.
2. Make changes on your branch, run the tests above, and push the branch.
3. Open a pull request to `main` so teammates can review it and GitHub Actions can run.
4. Merge after review and passing checks. Once Render is configured, a passing push to `main` triggers the Render demo deployment. AWS deployment is a separate pipeline.

Use GitHub issues or the project discussion to assign work and agree on AWS resource names. Never commit AWS access keys, passwords, private keys, `.env` files, or Terraform state files. Provide AWS permissions through IAM roles and share setup guidance—not credentials—with teammates.

## Free demo deployment with Render

This is the simple plan for showing the website update online when code is pushed to GitHub. It uses Render for the demo; it does not deploy to AWS ECS. The AWS/Terraform setup is separate and can create resources that cost money.

1. Create a Render account and connect the `NighterFlex/SpriteeCICD` GitHub repository.
2. Create a **Web Service** from that repository. Select the `main` branch, choose **Docker**, and use the `Dockerfile` in the repository root.
3. Choose the **Free** service plan. In the service's environment settings, set `PORT` to `80`, because the project's Nginx container listens on port 80.
4. In the Render service settings, turn **Auto-Deploy** off. Copy the service's **Deploy Hook** URL; keep it private.
5. In GitHub, open the repository's **Settings → Secrets and variables → Actions** and add a repository secret named `RENDER_DEPLOY_HOOK_URL`. Paste the Render Deploy Hook URL as its value. Do not put the URL in a file or share it publicly.
6. Open a pull request targeting `main`. GitHub Actions runs the website tests, builds the Docker image, and checks the Terraform files. Pull requests do not deploy.
7. After the checks pass, merge the pull request. The workflow sends Render's deploy hook only for a push to `main`, and asks Render to deploy that exact commit. Render builds it from the linked repository. Check the Render dashboard's deploy log and open the service URL to confirm the change is live.

Render's Free service may go to sleep after inactivity, so the first visit can take about a minute to wake up. Free services also have usage limits and can be suspended when limits are reached. Check the current Render plan and usage before the demo; free hosting is not a promise of unlimited service. This Render demo does not replace the AWS ECS deployment described in the project plan.
