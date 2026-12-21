# DevOps Engineer Learning Roadmap

Welcome to my DevOps learning repository. This repository documents my journey from Production Support to DevOps Engineering through theory, hands-on labs, projects, and interview preparation.

## Learning goals

- Build strong Linux and networking fundamentals.
- Learn Git and GitHub workflows.
- Practise Bash scripting and automation.
- Build and understand CI/CD pipelines.
- Learn containers with Docker.
- Learn cloud fundamentals and AWS.
- Understand Kubernetes and container orchestration.
- Learn Infrastructure as Code with Terraform.
- Implement monitoring and observability using Prometheus and Grafana.
- Build end-to-end DevOps projects and prepare for interviews.

## Roadmap

| Stage | Topic | What I will practise |
|---|---|---|
| 01 | Linux | Files, permissions, users, processes, services, logs, disk and memory checks |
| 02 | Networking | IP, DNS, ports, TCP/UDP, HTTP/HTTPS, SSH, troubleshooting |
| 03 | Git and GitHub | Repositories, commits, branches, merge, pull, push, conflicts |
| 04 | Bash scripting | Variables, conditions, loops, functions, cron, automation |
| 05 | Docker | Images, containers, Dockerfile, volumes, networks |
| 06 | CI/CD | Pipeline concepts, Jenkins, build, test and deployment |
| 07 | Cloud (AWS) | IAM, EC2, S3, VPC, security groups and basic cloud operations |
| 08 | Kubernetes | Pods, Deployments, Services, ConfigMaps, Secrets |
| 09 | Terraform | Providers, resources, variables, state and reusable infrastructure |
| 10 | Monitoring | Prometheus, Grafana, metrics, dashboards and alerting |
| 11 | Projects | Combine the tools in practical end-to-end projects |

## Repository layout

The `main` branch contains this roadmap and the stable overview of the repository.

Topic branches are used to practise and maintain topic-specific work:

- `linux` – Linux notes, commands, exercises and server-monitoring project.
- `networking` – Networking notes, troubleshooting exercises and interview questions.
- `git-github` – Git and GitHub notes, command reference, practical lab and tests.
- `bash-scripting` – Bash notes and automation exercises.
- `docker` – Docker notes and container labs.
- `ci-cd` – CI/CD and Jenkins notes and pipeline exercises.
- `aws` – AWS fundamentals and cloud labs.
- `kubernetes` – Kubernetes notes and cluster exercises.
- `terraform` – Infrastructure as Code notes and labs.
- `monitoring` – Prometheus and Grafana notes and monitoring labs.

A topic branch can be merged into `main` when its work is reviewed and ready. The topic folders can also be kept in `main` if a single-branch repository is preferred; branches are not required just to organize folders.

## How I study each topic

1. Read the notes and understand the concept.
2. Practise commands in a safe local lab or WSL environment.
3. Complete the practical exercises.
4. Answer interview questions without looking at the notes.
5. Record errors, fixes and lessons learned.
6. Commit and push useful updates to GitHub.

## Git workflow

```bash
git status
git switch main
git pull
git switch -c topic-branch
# make and test changes
git add .
git commit -m "Describe the changes"
git push -u origin topic-branch
```

After review, merge the topic branch into `main` using a GitHub pull request or a deliberate local merge.

## Safety rules

- Do not commit passwords, API keys, access tokens, private keys or production secrets.
- Practise on test systems; do not run unfamiliar commands on production servers.
- Review `git status` and `git diff` before committing.
- Do not force-push to shared branches.
- Keep practical project documentation clear and reproducible.

## Progress tracker

Update this section as each stage is completed.

- [ ] Linux
- [ ] Networking
- [ ] Git and GitHub
- [ ] Bash scripting
- [ ] Docker
- [ ] CI/CD
- [ ] AWS
- [ ] Kubernetes
- [ ] Terraform
- [ ] Prometheus and Grafana
- [ ] End-to-end DevOps projects
