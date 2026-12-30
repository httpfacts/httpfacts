<div align="center">

<img src="assets/header.png" width="100%" alt="Anjali Shukla · Cloud, DevOps & AI · 2× AWS Certified" />

<img src="assets/engineering-roles.gif" width="100%" alt="Engineering focus: Cloud Engineer, DevOps Engineer, Forward Deployed Engineer, Cloud Solutions Architect" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anjali%20Shukla-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anjalishukla2609/)
[![GitHub](https://img.shields.io/badge/GitHub-httpfacts-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/httpfacts)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shuklaanjali059@gmail.com)
[![NEXUS](https://img.shields.io/badge/NEXUS-Source%20Code-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/httpfacts/Nexus-Governance-CI-Pipeline)

</div>

## About me

I'm Anjali Shukla, a **Cloud & DevOps Engineer** based in Mumbai. I build cloud infrastructure, automate software delivery, and develop AI-assisted engineering tools. My focus is the full path from code to a running system: architecture, deployment, networking, reliability and troubleshooting.

- ☁️ **Cloud engineering:** AWS infrastructure, networking, Linux administration and container deployment.
- ⚙️ **DevOps + AI:** Built NEXUS, a policy-driven governance platform for AI-assisted CI/CD remediation.
- 🏅 **2× AWS Certified:** Cloud Practitioner and AI Practitioner; published research on CI/CD governance.
- 🏗️ **Engineering direction:** Cloud solutions architecture and forward-deployed engineering, bringing practical infrastructure and automation to real problems.

## Featured engineering project

<table>
<tr>
<td width="100%">

<h3>🚀 NEXUS — Policy-Driven CI/CD Governance Platform</h3>

<p><img src="https://img.shields.io/badge/STATUS-Built%20%26%20deployed-238636?style=flat-square" alt="Built and deployed"> <img src="https://img.shields.io/badge/RESEARCH-Published-7C3AED?style=flat-square" alt="Published research"> <img src="https://img.shields.io/badge/DEPLOYMENT-AWS%20EC2-FF9900?style=flat-square" alt="AWS EC2 deployment"></p>

AI can recommend a repair when a CI pipeline fails, but should it be allowed to change the rules that govern the pipeline itself? NEXUS classifies proposed changes with an explicit policy boundary. Routine application changes can be eligible for an automated PR, while workflow, permission and other sensitive changes require human approval.

**Stack:** React · Node.js / Express · GitHub MCP · GitLab REST · AI provider · Docker · Nginx · AWS EC2

**[View source code](https://github.com/httpfacts/Nexus-Governance-CI-Pipeline)** · **[Deployment configuration](https://github.com/httpfacts/Nexus-Governance-CI-Pipeline/blob/main/docker-compose.yml)** · **[Policy rules](https://github.com/httpfacts/Nexus-Governance-CI-Pipeline/blob/main/backend/policy/policy.yaml)**

</td>
</tr>
<tr><td><img src="assets/nexus-pipeline.png" width="100%" alt="Real NEXUS application screenshot showing an OWASP dependency-check failure and data-plane/control-plane classification"></td></tr>
</table>

*Actual local application recording, September 2026: the dashboard identifies a failing CI run and classifies affected files.*

<details open>
<summary><b>System architecture</b></summary>
<br>
<img src="assets/nexus-architecture.png" alt="Architecture showing GitHub and GitLab connection, pipeline failure detection, policy classification, AI suggestion, safe PR or human review" width="100%">
</details>

### What the system does

<table>
<tr>
<td width="50%">
<b>AI-generated repair suggestion</b><br><br>
<img src="assets/nexus-suggestion.png" alt="Actual NEXUS screenshot of suggested YAML changes" width="100%">
<br><sub>Generated patch presented for inspection and editing.</sub>
</td>
<td width="50%">
<b>Human approval boundary</b><br><br>
<img src="assets/nexus-review.png" alt="Actual NEXUS screenshot displaying blocked automatic PR for high-risk control-plane change" width="100%">
<br><sub>Sensitive changes are blocked from automatic PR creation.</sub>
</td>
</tr>
</table>

### Reproducible policy check

<img src="assets/classifier-proof.png" width="100%" alt="Actual local classifier output for safe, mixed-risk and unknown-file cases">

The public implementation was reproduced locally against commit [`16febea`](https://github.com/httpfacts/Nexus-Governance-CI-Pipeline/commit/16febead25be0fff4ebcc0d3f9d3c072d5d156fe). The all-data-plane case exited with code 0; mixed and unknown files escalated with exit code 1. [Full command transcript](assets/nexus-classifier-run.txt) · [Classifier source](https://github.com/httpfacts/Nexus-Governance-CI-Pipeline/blob/main/backend/classify.js)

> **Engineering lesson:** a working AI-generated patch is not enough; authorization must be determined separately by policy.

## Hands-on AWS infrastructure

<img src="assets/cloud-labs.png" width="100%" alt="Architecture illustrations for multi-tier AWS infrastructure and Tokyo–Seoul site-to-site VPN lab">

| Lab area | What I practiced |
| :--- | :--- |
| **Networking** | VPC, public/private subnets, route tables, NAT, security groups, VPC endpoints, peering and Transit Gateway |
| **Availability** | Application Load Balancer, EC2 Auto Scaling, RDS Multi-AZ and read replicas |
| **Hybrid connectivity** | Tokyo–Seoul site-to-site VPN using Libreswan |
| **Operations** | Linux diagnostics, logs, CloudWatch, DNS and service troubleshooting |

My cloud lab write-ups and screenshots are documented in my [LinkedIn activity](https://www.linkedin.com/in/anjalishukla2609/). The diagrams above are architecture illustrations, not production screenshots.

## Technical toolkit

<img src="assets/toolkit.png" width="100%" alt="Cloud, containers, CI/CD, scripting, and observability tools with brand icons" />

**AWS services:** EC2 · S3 · VPC · IAM · RDS · Route 53 · Lambda · CloudWatch · EFS · CloudFront

**Currently strengthening:** Kubernetes · Terraform · Prometheus · Grafana

## Certifications & training

<div align="center">
<table>
<tr>
<td align="center" width="50%">
<a href="https://www.credly.com/badges/e6ff1170-696e-4adb-877c-8f260c159302/public_url"><img src="assets/aws-cloud-practitioner.png" alt="AWS Certified Cloud Practitioner credential badge" width="136"></a><br>
<b>AWS Certified Cloud Practitioner</b><br><sub>October 2026</sub>
</td>
<td align="center" width="50%">
<a href="https://www.credly.com/badges/c3afaa90-b7f0-4211-bc0d-f76e9cb1d44c/public_url"><img src="assets/aws-ai-practitioner.png" alt="AWS Certified AI Practitioner credential badge" width="136"></a><br>
<b>AWS Certified AI Practitioner</b><br><sub>September 2026</sub>
</td>
</tr>
</table>
</div>

- Oracle Cloud Infrastructure Foundations
- Google Cloud Associate Cloud Engineer
- Zscaler Networking Virtual Internship (EduSkills, April–June 2026) — networking fundamentals and zero-trust architecture

## Research publication

**NEXUS: A Policy-Driven Governance Layer for Authority Transfer in Self-Healing CI/CD Pipelines**

*Journal of Emerging Technologies and Innovative Research (JETIR), September 2026*

Co-authored applied research on restricting AI-assisted CI/CD remediation through an auditable policy boundary.

[![Paper](https://img.shields.io/badge/Read%20research-JETIR%20%7C%202026-7C3AED?style=for-the-badge&logo=readthedocs&logoColor=white)](https://jetir.org/viewpaperforall.php?paper=JETIR2609182)

## Let's connect

Let's connect around **Cloud Engineering, DevOps, Forward Deployed Engineering and AI-assisted automation**. My long-term direction is Cloud Solutions Architecture.

[LinkedIn](https://www.linkedin.com/in/anjalishukla2609/) · [Email](mailto:shuklaanjali059@gmail.com) · [Medium](https://medium.com/@shuklaanjali059)
