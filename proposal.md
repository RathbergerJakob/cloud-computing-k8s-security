# Project Proposal: Kubernetes Runtime Security with Unguard, Invadium and Falco

Cloud Computing (KV), JKU, WS 2026/27

## Team

| Name | Student ID |
|------|------------|
| Simon Feiler | k12427161 |
| Jakob Rathberger | k12408618 |
| Simon Sperr | k12408675 |
| Aleksandar Stojanović | k12411325 |

## Summary

We build a small, self-contained lab on a local Kubernetes cluster to answer one question: if an attacker exploits a vulnerable microservice, can we see it happen at runtime? The lab has three parts: a deliberately vulnerable target application (Unguard), a tool that launches attacks against it in a repeatable way (Invadium), and a runtime threat detection tool (Falco). We run real exploits against the target and evaluate which of them Falco detects with its default rules, which ones need custom rules, and which ones stay invisible.

## Background and Motivation

### Why runtime security?

Most security work in Kubernetes happens *before* a workload runs: scanning images for known CVEs, checking manifests for misconfigurations, enforcing policies at admission time. These checks are important, but they cannot catch everything:

- Vulnerabilities in application code (e.g. command injection, SSRF) are usually not visible to an image scanner.
- Zero-day vulnerabilities are unknown at build time by definition.
- A container that was "clean" when it was deployed can still be compromised later.

Runtime security closes this gap by watching what containers actually *do* while they run: which processes they start, which files they open, which network connections they make. When a web service suddenly spawns a shell or reads `/etc/shadow`, that is suspicious, no matter which vulnerability made it possible.

### Why is this harder in Kubernetes?

In a cluster, an application is split into many small services, each running in its own short-lived container. Pods are created, rescheduled and deleted all the time, and an attacker who gets into one service can try to move on to others or to the Kubernetes API itself. Classic host-based intrusion detection does not understand this context. A runtime tool for Kubernetes needs to know which pod, namespace and container image an event belongs to, so that an alert is actually useful.

### Why this setup?

To evaluate a detection tool, we need attacks to detect. Attacking a production system is obviously not an option, and most demo applications are built to work well, not to be broken. That is why we combine three open source tools that were built for exactly this purpose:

- **Unguard** gives us a realistic microservice application with known, documented vulnerabilities.
- **Invadium** lets us run each exploit the same way every time, from inside the cluster, so results are reproducible and easy to demo.
- **Falco** is a widely used, CNCF-graduated runtime security tool for Kubernetes, which makes it a natural choice to evaluate.

## Tools

### Kubernetes (kind)

All components run in a local Kubernetes cluster created with [kind](https://kind.sigs.k8s.io/) ("Kubernetes in Docker"). kind runs cluster nodes as Docker containers, so each team member can create and delete the full environment on their own machine. We intentionally run locally: Unguard is insecure by design and should not be exposed to the internet.

### Unguard: the target

[Unguard](https://github.com/dynatrace-oss/unguard) is an open source project by Dynatrace. It is an intentionally insecure Twitter-like web application made of many microservices written in different languages (Java, .NET, Node.js, PHP, Go, Python), backed by MariaDB and Redis, with an Envoy proxy in front. Its vulnerabilities include, among others:

- server-side request forgery (SSRF) in the proxy service
- command injection and SQL injection in several services
- JWT key confusion in the authentication service
- vulnerable third-party libraries (e.g. an outdated `jackson-databind`)

Because the services use different languages and frameworks, a successful exploit looks different at runtime depending on which service is attacked. This makes Unguard a good test bed for a detection tool.

### Invadium: the attacker

[Invadium](https://github.com/dynatrace-oss/invadium) is an open source tool (also by Dynatrace) that runs exploits as short-lived containers. Each exploit is described in a YAML file as a container image plus a list of steps (shell commands). In Kubernetes mode, Invadium starts a new pod for each exploit, runs the steps via `kubectl exec`, streams the output to a web frontend and deletes the pod afterwards.

This gives us two things: exploits are repeatable (same image, same commands every time) and they run from inside the cluster, just like an attacker who already has a foothold in another workload. Invadium was developed as part of the diploma thesis of our team member Jakob Rathberger. It only ships generic tools (e.g. `nmap`, `sqlmap`) and no exploits for Unguard, so part of our work is to write these.

### Falco: the detector

[Falco](https://falco.org) is a CNCF-graduated runtime security tool. It observes system calls of all containers on a node (using eBPF), enriches them with Kubernetes metadata (pod, namespace, image) and checks them against a set of rules. A rule is a condition such as "a shell was spawned in a container" or "a sensitive file was read"; when it matches, Falco raises an alert. Falco ships with a default rule set, and custom rules can be added in YAML.

## Architecture

1. The presenter starts an exploit in the Invadium web UI.
2. Invadium creates an exploit pod and runs its steps, which send malicious requests to Unguard through the Envoy proxy.
3. If the exploit succeeds, the attacked Unguard service does something it normally would not do (e.g. start a process, read a file, open a connection).
4. Falco, running on every node, sees the resulting system calls and raises an alert if a rule matches.

## Goals and Research Questions

We want to answer the following questions:

1. **Coverage:** Which of our exploits does Falco detect with its default rules, and which does it miss?
2. **Extensibility:** For the missed attacks, can we write custom Falco rules that detect them? How specific do these rules have to be?
3. **Limits:** Are there attacks that Falco cannot detect in principle, because they leave no unusual trace at the system call level (e.g. an SQL injection that only returns extra data over an existing database connection)?
4. **(Optional) Response:** Can we react automatically to an alert, e.g. by deleting the attacked pod?

## Scope

What we will do:

1. Set up a local Kubernetes cluster and deploy Unguard and Invadium.
2. Write or migrate 2–5 exploits for Unguard vulnerabilities so they run in Invadium (e.g. command injection, SSRF, reading sensitive files).
3. Install Falco and run our exploits against Unguard.
4. Evaluate Falco's capabilities:
   - which attacks Falco's default rules detect
   - custom Falco rules for attacks the default rules miss
   - (optional) reacting automatically to an alert, e.g. deleting the attacked pod

Out of scope:

- Deployment to a public cloud provider. Everything runs locally, because the target is insecure by design.
- Comparing Falco with other runtime security tools.
- Fixing the vulnerabilities in Unguard.

## Expected Results

- Reproducible setup documentation, so anyone can recreate the cluster with Unguard, Invadium and Falco.
- 2–5 Invadium exploit definitions for Unguard vulnerabilities.
- A set of custom Falco rules for attacks the default rules miss.
- An overview table that lists, for each exploit, whether it was detected by default rules, detected only with a custom rule, or not detected at all, with a short explanation why.

## Planned Demo

1. Show the running cluster with Unguard, Invadium and Falco.
2. Start an exploit from Invadium against Unguard and show its effect (e.g. data read from a file inside the attacked container).
3. Show the matching Falco alert in real time and explain which rule triggered it.
4. Show an attack that the default rules miss, then the custom rule that catches it.
5. (Optional) Show an automatic reaction to an alert.

## Milestones

| # | Milestone | Deadline |
|---|-----------|----------|
| 1 | Proposal on GitHub | 02.12.2026 |
| 2 | Cluster running with Unguard and Invadium | 09.12.2026 |
| 3 | Exploits running in Invadium | 16.12.2026 |
| 4 | Falco installed, default + custom rules tested | 23.12.2026 |
| 5 | Final submission | 06.01.2027 |
| 6 | Final presentation | 13.01.2027 |

## Responsibilities

| Who | What |
|-----|------|
| Simon Sperr | Cluster setup, deploying Unguard and Invadium |
| Jakob Rathberger, Simon Feiler | Writing/migrating exploits for Invadium |
| Aleksandar Stojanović | Falco setup, default and custom rules |