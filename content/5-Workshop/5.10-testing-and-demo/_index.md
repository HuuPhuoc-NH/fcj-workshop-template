---
title: "Testing, Validation & Demo"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# Testing, Validation and Demo

Validate the deployment in layers: workflow result, frontend asset, Cognito sign-in, authenticated API, database connectivity, AI job, worker result, and monitoring signal. Use non-sensitive test data.

If the release is unhealthy, keep the previous frontend release, preserve logs, and follow the team's rollback decision. Do not claim a rollback was tested unless it was actually performed safely.

> **Image placeholder — `5.10-01-github-actions-green.png`**  
> Capture a successful deployment workflow.

> **Image placeholder — `5.10-02-application-demo.png`**  
> Capture the running application and one representative successful operation.

> **Image placeholder — `5.10-03-health-and-monitoring.png`**  
> Capture health/auth checks and a CloudWatch signal without tokens.
