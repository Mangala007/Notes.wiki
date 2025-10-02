1. Version Control Tools

Purpose → Track code changes, enable collaboration.

Git

Distributed Version Control System.

Every developer has a copy of the repo.

Example:

git clone https://github.com/myapp.git
git checkout -b new-feature
git push origin new-feature


Use: Manage branches, merge changes, roll back.

GitHub / GitLab / Bitbucket

Platforms that host Git repos online.

Add features: Pull requests, issues, CI/CD integration.

Example: Push code → GitHub → Jenkins pipeline starts.

CodeRabbit

AI-based code review assistant.

Reads Pull Requests → suggests improvements, catches bugs.

Example: Developer commits → CodeRabbit highlights insecure code.

🔹 2. CI/CD (Continuous Integration & Continuous Deployment)

Purpose → Automate build, test, and deployment.

Jenkins

Automation server, most popular CI/CD tool.

Pipelines (written in Groovy/DSL) → build/test/deploy.

Example: Jenkins job → Build Docker image → Push to DockerHub.

GitHub Actions / GitLab CI / Bitbucket Pipelines

CI/CD built into repo platforms.

Example: Push code → GitHub Action runs tests automatically.

CircleCI / Travis CI

Cloud-based CI/CD.

Easier setup for small teams.

Harness

AI-powered CI/CD platform.

Feature flag deployment (roll out features gradually).

🔹 3. Containerization

Purpose → Package apps & dependencies into portable containers.

Docker

Creates & runs containers.

Example:

docker build -t myapp:v1 .
docker run -p 8080:8080 myapp:v1


App runs the same on dev, test, and production.

Podman

Docker alternative, rootless (no need for root privileges).

Buildah / Kaniko

Build images without Docker daemon (used in CI/CD pipelines).

🔹 4. Container Orchestration

Purpose → Manage containers at scale.

Kubernetes (K8s)

Automates container deployment, scaling, self-healing.

Example: Run 10 replicas of a web app → Kubernetes auto-balances them.

Docker Swarm

Simpler orchestration tool, tightly integrated with Docker.

OpenShift

Enterprise Kubernetes (by Red Hat), includes DevOps pipelines.

🔹 5. Infrastructure as Code (IaC)

Purpose → Manage servers/cloud using code.

Terraform

Multi-cloud provisioning (AWS, Azure, GCP).

Example: main.tf creates 2 EC2 instances + VPC.

Ansible

Configuration management (YAML playbooks).

Example: Install Nginx on 50 servers with 1 command.

Puppet / Chef

Automate server setup (used in big enterprise).

Pulumi

IaC using real programming languages (Python, JS, Go).

🔹 6. Monitoring & Logging

Purpose → Observe system health, performance, and logs.

Prometheus

Collects time-series metrics.

Example: CPU usage of containers.

Grafana

Visualizes metrics with dashboards.

Example: Real-time graphs of app performance.

Datadog

Cloud-based monitoring, APM, logs, security.

Example: Track API response times, errors.

Splunk

Enterprise log analytics & SIEM (security).

Example: Search logs → detect failed logins.

ELK Stack (Elasticsearch, Logstash, Kibana)

Log pipeline: Collect, store, visualize logs.

Nagios / Zabbix

Infrastructure & network monitoring.

🔹 7. Security & Compliance (DevSecOps)

Purpose → Integrate security into DevOps.

HashiCorp Vault

Store/manage secrets, API keys, tokens.

Example: Vault provides DB password to Jenkins securely.

SonarQube

Code quality scanner (bugs, vulnerabilities).

Snyk

Scans dependencies (npm, pip) for vulnerabilities.

Aqua Security / Prisma Cloud

Container & Kubernetes security platforms.

🔹 8. Collaboration & Communication

Purpose → Teamwork, alerts, project tracking.

Slack / Microsoft Teams

Alerts from Jenkins, Kubernetes, Grafana.

JIRA / Trello / ClickUp

Agile project management (sprint boards, issues).

Confluence / Notion

Knowledge base, documentation.

🔹 9. Testing & Quality Automation

Purpose → Automate code & app testing.

Selenium → Automated browser testing.

JUnit / PyTest / Mocha → Unit testing frameworks.

Postman / Newman → API testing automation.

CodeRabbit → (again fits here) AI code review.

🔹 10. Other Utilities & Advanced Tools

Helm → Kubernetes package manager (like apt/yum for K8s apps).

ArgoCD → GitOps continuous delivery (deploy directly from Git repo).

FluxCD → GitOps tool for Kubernetes.

Istio / Linkerd → Service mesh (traffic routing, security, observability).

📌 Example Full DevOps Pipeline (with these tools)

Plan & Code: Git + CodeRabbit for reviews.

Build: Jenkins/GitHub Actions compiles app.

Test: Selenium + PyTest + Postman.

Package: Docker container built.

Deploy: Terraform provisions infra → Kubernetes deploys with Helm.

Monitor: Prometheus + Grafana + Datadog.

Logs & Security: Splunk + Vault + Snyk.

Collaboration: Alerts to Slack + tasks in JIRA.

⚡ By combining these, you get end-to-end automatio