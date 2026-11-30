# Project Proposal: Kubernetes Runtime Security with Unguard, Invadium and Falco

Cloud Computing (KV), JKU, WS 2026/27

## Team

| Name | Student ID |
|------|------------|
| Simon Feiler | k12427161 |
| Jakob Rathberger | k12408618 |
| Simon Sperr | k12408675 |
| Aleksandar Stojanović | k12411325 |

## Idea

Most demo apps are built to work well. For security, we want the opposite: an app that is easy to attack, so we can see what an attack looks like inside a Kubernetes cluster and whether we can detect it.

We deploy the deliberately vulnerable microservice app **Unguard** on Kubernetes. Then we use **Invadium** to run attacks against it in a repeatable way. Since Invadium does not come with exploits for all Unguard vulnerabilities, we write or migrate some of the exploits from Unguard into Invadium. Finally, we add **Falco** to the cluster and use our exploits to show what Falco can detect at runtime, and what it can't.

## Tools

- **Kubernetes** (local cluster, e.g. kind): where everything runs
- **Unguard** ([github.com/dynatrace-oss/unguard](https://github.com/dynatrace-oss/unguard), Dynatrace open source): an intentionally insecure microservice app. It is our attack target.
- **Invadium** ([github.com/dynatrace-oss/invadium](https://github.com/dynatrace-oss/invadium), Dynatrace open source): a tool that runs exploits as short-lived containers in the cluster. We use it to start our attacks the same way each time. Invadium was developed as part of the diploma thesis of our team member Jakob Rathberger.
- **Falco** ([falco.org](https://falco.org)): runtime security tool that watches system calls of containers and raises alerts based on rules

## Scope

What we will do:

1. Set up a local Kubernetes cluster and deploy Unguard and Invadium.
2. Write or migrate a 2-5 exploits for Unguard vulnerabilities so they run in Invadium (e.g. command injection, SSRF, reading sensitive files).
3. Install Falco and run our exploits against Unguard.
4. Show Falco's capabilities:
   - which attacks Falco's default rules detect
   - custom Falco rules for attacks the default rules miss
   - (optional) reacting automatically to an alert, e.g. deleting the attacked pod

## Planned Demo

1. Show the running cluster with Unguard, Invadium and Falco.
2. Start an exploit from Invadium against Unguard.
3. Showcase the capabilities of Falco

## Milestones

| # | Milestone | Deadline |
|---|-----------|----------|
| 1 | Proposal on GitHub | 02.12.2026 |
| 2 | Cluster running with Unguard and Invadium | 09.12.2026 |
| 3 | Exploits running in Invadium | 16.12.2026 |
| 4 | Falco installed, default + custom rules tested | 23.12.2026 |
| 5 | Final submission  | 06.01.2027 |
| 6 | Final presentation | 13.01.2027 |

## Responsibilities

| Who | What |
|-----|------|
| Simon Sperr | Cluster setup, deploying Unguard and Invadium |
| Jakob Rathberger, Simon Feiler | Writing/migrating exploits for Invadium |
| Aleksandar Stojanović | Falco setup, default and custom rules |
