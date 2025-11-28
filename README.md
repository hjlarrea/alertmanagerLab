# Introduction

This repository contains a simple lab environment for testing how Alertmanager can create Jira issues when a Prometheus alert fires.
The goal is to provide a small, self-contained setup where you can:
- Start Prometheus and Alertmanager locally
- Trigger a test alert
- Watch Alertmanager open a Jira ticket automatically
- Adjust templates and routing to understand how the integration behaves

This is meant for experimentation and learning—not production use.

# What I learnt during the exercise?

- `jira_configs` are supported from AlertManager v0.28 on-wards
- v0.28 consumes a Jira API endpoint that's deprecated in Jira Cloud, therefore the minimum version as of today which actually works with Jira is v0.29

# How to test

1. Update the following configurations in the `alertmanager/alertmanager.yml` file:
- `api_url: 'https://yourJiraInstance.atlassian.net/rest/api/2/'` with your Jira instance hostname.
- `username` with the email associated with the API Key for the integration.
- `password` with the API Key created under the previous noted email.
- `project` with the project key in which the ticket will be created.

2. Start the environment by running `docker compose up -d`

3. Once the environment is up and running, run this `curl` command. You should see a ticket being created in Jira.

```bash
curl -X POST http://localhost:9093/api/v2/alerts \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "labels": {
        "alertname": "DiskUsageGrowingTooFast",
        "severity": "warning",
        "team": "test",
        "instance": "test-instance",
        "mountpoint": "/"
      },
      "annotations": {
        "summary": "Test alert for Jira integration (curl)",
        "description": "This is a synthetic alert posted directly to Alertmanager."
      }
    }
  ]'
  ```