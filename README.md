# jenkins-cicd-pipeline

A Jenkins pipeline that tests, builds and deploys a small Node.js (Express) app with Docker. Jenkins polls this repo, and every new commit on `main` starts the pipeline automatically.

This is my submission for Task 2 of the DevOps Internship (Elevate Labs).

## Pipeline stages

The pipeline is defined in the `Jenkinsfile` (declarative pipeline) in the repo root.

1. **Checkout**: pulls the latest code from GitHub
2. **Build**: checks Node and npm versions and installs dependencies with `npm ci`
3. **Test**: runs the Jest tests with `npm test`
4. **Docker Build**: builds the image from the `Dockerfile`, tagged with the build number and `latest`
5. **Deploy**: removes the old container, starts the new one on port 3000 and checks `/health` with `curl`

If any stage fails, the pipeline stops and the later stages do not run. A post section prints whether the build succeeded or failed.

## Trigger on commit

The job uses **Poll SCM** with the schedule `H/2 * * * *`, so Jenkins checks the repo roughly every 2 minutes and starts a build when it finds a new commit. Build #2 was started this way (see the screenshots).

## Setup

- Jenkins 2.580.3 (LTS) running from `jenkins.war` with Java 25, inside a GitHub Codespace
- Plugins: the suggested plugins from the setup wizard
- Docker, Node.js 24 and Git are installed on the same machine, so the pipeline uses them directly
- Job type: **Pipeline**, definition **Pipeline script from SCM**, Git repo `https://github.com/binnith-hub/jenkins-cicd-pipeline.git`, branch `*/main`, script path `Jenkinsfile`

## Project structure

```
Jenkinsfile        pipeline definition
Dockerfile         image definition (node:24-alpine)
.dockerignore      files excluded from the image
src/app.js         Express app (routes)
src/server.js      starts the server
test/app.test.js   Jest and Supertest tests
screenshots/       proof of the pipeline runs
```

## Endpoints

| Route | Response |
|---|---|
| `GET /` | Greeting message |
| `GET /health` | `{"status":"ok"}` |

## Run locally

```bash
npm install
npm test
npm start
```

## Screenshots

**Stage view (all 5 stages passed, builds #1 and #2)**

![Jenkins stage view](screenshots/01-jenkins-stage-view.png)

**Build #1 console output**

![Build 1 console](screenshots/02-build1-console-success.png)

**Build #2 started by an SCM change (commit trigger)**

![Build 2 trigger](screenshots/03-build2-scm-trigger.png)

**Job configuration**

**Job configuration: trigger (Poll SCM every 2 minutes)**

![Job triggers](screenshots/04a-job-triggers.png)

**Job configuration: pipeline from Git (branch main, Jenkinsfile)**

![Job pipeline](screenshots/04b-job-pipeline.png)

**App running after deployment**

![App running](screenshots/05-app-running.png)

## Notes

- The Jenkinsfile uses a declarative pipeline, which is easier to read and validate than a scripted one.
- The image is tagged with `BUILD_NUMBER`, so each deployment can be traced to a Jenkins build.
- The Deploy stage ends with a health check, so a container that starts but does not respond fails the build.
- Polling was used for the trigger because the Jenkins instance runs inside a Codespace. A GitHub webhook would trigger builds instantly if Jenkins had a public URL.