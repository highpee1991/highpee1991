# Hi, I'm Ipadeola O. Taiwo 👋

### Cloud & DevOps Engineer | Azure | Terraform | Docker | GitHub Actions | CI/CD

I'm a software engineering professional with a growing focus on Cloud and DevOps engineering.

Over time, I've become particularly interested in what happens behind an application: how infrastructure is provisioned, how services communicate, how deployments are automated, and what happens when something goes wrong.

Most of my recent hands-on work has been around Microsoft Azure, Terraform, Docker, GitHub Actions, Linux, cloud networking and deployment automation. I've worked on containerising applications, building and managing cloud infrastructure, configuring CI/CD workflows, and deploying services into Azure environments.

I enjoy building things, understanding why they work, and investigating them when they don't. I also document my projects, including the mistakes, debugging process and lessons I pick up along the way.

📍 Lagos, Nigeria · Open to remote and on-site opportunities.

[Portfolio](https://www.taiwoipadeola.space) · [LinkedIn](https://www.linkedin.com/in/ipadeola-taiwo/) · [DEV.to](https://dev.to/highpee1991) · [Hashnode](https://highpeedev.hashnode.dev) · [Email](mailto:ipadeola.it@gmail.com)

---

## What I've been working on

My recent work has focused on building and managing Azure infrastructure with Terraform, automating deployments, and getting applications running in cloud environments.

Here are some of the projects I've spent time working on.

## Featured Projects

### 1. [PayNaija Support Desk](https://github.com/highpee1991/paynaija-support)

**React · Node.js · PostgreSQL · Docker · Azure Container Registry · Azure Container Instances · Terraform · GitHub Actions**

This is my most complete cloud project so far.

I built and deployed a three-tier support ticket application on Azure. It has a React frontend, a Node.js/Express API and a PostgreSQL database.

The interesting part for me was putting the infrastructure together: private networking, Azure Container Instances, Azure Container Registry, Application Gateway, HTTPS, Key Vault and monitoring.

I also automated infrastructure deployment with Terraform and GitHub Actions, using OIDC for Azure authentication and remote state for Terraform.

Getting everything working wasn't straightforward. I had to investigate Terraform state drift, changing container IP addresses, Application Gateway backend health, Key Vault network restrictions and deployment workflow failures.

I documented the architecture, implementation and troubleshooting process.

- [View the source code](https://github.com/highpee1991/paynaija-support)
- [View the live application](https://support.taiwoipadeola.space)
- [Read the DEV.to walkthrough](https://dev.to/highpee1991/building-paynaija-support-desk-on-azure-a-three-tier-deployment-with-terraform-and-github-actions-1eeg)
- [Read on Hashnode](https://highpeedev.hashnode.dev/building-paynaija-support-desk-on-azure-a-three-tier-deployment-with-terraform-and-github-actions)

### 2. [Terraform CI/CD Pipeline](https://github.com/highpee1991/terraform-cicd-pipeline)

**Terraform · Azure · GitHub Actions · HCL**

I wanted to understand how Terraform fits into an automated deployment workflow, rather than running every command manually.

This project explores Terraform validation, planning, artifact handling and controlled infrastructure deployment through GitHub Actions.

I also spent time debugging workflow failures and understanding how changes move from a commit to an infrastructure deployment.

### 3. [Terraform Enterprise Infrastructure](https://github.com/highpee1991/terraform-enterprise)

**Terraform · Azure · Modules · Remote State**

This project explores reusable Terraform modules and how the same infrastructure code can support separate environments.

I worked with Azure Blob Storage for remote state and explored state locking, environment separation and state recovery.

### 4. [Terraform Azure Infrastructure](https://github.com/highpee1991/terraform-IAC)

**Terraform · Azure Virtual Machines · Storage · Remote Backend**

A hands-on project focused on provisioning Azure resources with Terraform.

It helped me understand remote state configuration, state locking, networking resources and the importance of checking how resources are associated—not just whether Terraform reports a successful deployment.

### 5. [Terraform Virtual Machine Deployment](https://github.com/highpee1991/Terraform-Virtual-Machine-Deployment)

**Terraform · Azure VM · Ubuntu · Nginx**

An end-to-end exercise in provisioning an Azure Linux virtual machine and configuring an Nginx web server using Terraform.

### 6. [Azure CLI Lab](https://github.com/highpee1991/azure-cli-lab)

**Azure CLI · Bash · Linux · Nginx · NSG · SCP**

A project where I deployed a website to an Azure virtual machine using the command line instead of relying on the Azure Portal.

It gave me practical experience with VM provisioning, networking, file transfers and Bash-based automation.

---

## Technologies I work with

I'm strongest in the areas I've had the opportunity to use repeatedly in my projects. I'm continuing to deepen my experience in the others.

| Area | Technologies |
|---|---|
| Cloud | Microsoft Azure, Azure CLI, AWS fundamentals |
| Infrastructure as Code | Terraform, HCL, reusable modules, remote state, state locking |
| Containers | Docker, Dockerfiles, Docker images, containerisation, Azure Container Registry, Azure Container Instances |
| CI/CD | GitHub Actions, automated builds, image publishing, Terraform workflows |
| Networking | VNet, Subnets, NSGs, NAT Gateway, Application Gateway, Private DNS |
| Identity and Security | Microsoft Entra ID, Azure RBAC, Managed Identity, OIDC, Key Vault |
| Monitoring | Azure Monitor, Log Analytics, diagnostic settings, alerts |
| Operating Systems | Linux, Ubuntu |
| Scripting and Development | Bash, Python, Java, JavaScript, SQL |
| Version Control | Git, GitHub |

---

## A little about how I learn

I don't like stopping at a successful deployment.

I want to know what Terraform actually changed, why a network rule isn't working, why a container is unhealthy, or why a deployment pipeline failed.

That curiosity has influenced how I approach my projects. I try to investigate problems, verify assumptions, fix the underlying issue and document what I learned.

I've been sharing some of that process through technical articles on DEV.to and Hashnode.

### Some of my writing

- [Building a Terraform CI/CD Pipeline With GitHub Actions](https://dev.to/highpee1991/building-a-terraform-cicd-pipeline-with-github-actions-and-debugging-every-single-thing-that-15bf)
- [Refactoring Terraform Into Reusable Modules](https://dev.to/highpee1991/refactoring-terraform-infrastructure-into-reusable-modules-multi-environment-one-codebase-39a)
- [Building Enterprise Azure Infrastructure With Terraform and Remote State](https://dev.to/highpee1991/building-enterprise-azure-infrastructure-with-terraform-and-remote-state-5bm2)
- [Deploying a Website on Azure Using Only the CLI](https://dev.to/highpee1991/i-deployed-a-live-website-on-azure-using-only-the-cli-no-portal-no-clicking-4men)
- [Building PayNaija Support Desk on Azure](https://dev.to/highpee1991/building-paynaija-support-desk-on-azure-a-three-tier-deployment-with-terraform-and-github-actions-1eeg)

[More articles on DEV.to](https://dev.to/highpee1991) · [More articles on Hashnode](https://highpeedev.hashnode.dev)

---

## Certifications and Learning

- Cloud & DevOps Engineering Certificate — Hagital Consulting, September 2026
- LFS101 — Introduction to Linux, The Linux Foundation
- LFS158 — Introduction to Kubernetes, The Linux Foundation
- LFS250 — Kubernetes and Cloud Native Essentials, The Linux Foundation
- Google Cybersecurity Professional Certificate — Google/Coursera
- Microsoft AI Skills Fest 2026 — Microsoft

---

## What's next?

I'm continuing to improve my skills in Azure infrastructure, Terraform, deployment automation, cloud security and monitoring.

I'm also interested in working with teams where I can contribute to real engineering work, learn from experienced engineers and take responsibility for the systems I'm helping to build.

I'm open to opportunities in Cloud Engineering, DevOps, Azure Infrastructure and related engineering roles.

If you're working on something interesting in these areas, feel free to connect.

📧 [ipadeola.it@gmail.com](mailto:ipadeola.it@gmail.com)

🌐 [taiwoipadeola.space](https://www.taiwoipadeola.space)

---

<div align="center">

**Thanks for stopping by.**

*I believe the best way to understand infrastructure is to build it, troubleshoot it and understand what happened.*

</div>
