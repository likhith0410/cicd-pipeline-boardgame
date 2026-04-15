# 🚀 Production-Grade DevOps CI/CD Pipeline — Board Game App

[![Project Status](https://img.shields.io/badge/Status-Production%20Ready-success)](https://github.com/likhith0410/cicd-pipeline-boardgame)
[![Pipeline](https://img.shields.io/badge/Pipeline-13%20Stages-blue)](https://github.com/likhith0410/cicd-pipeline-boardgame)
[![Kubernetes](https://img.shields.io/badge/Deployment-Kubernetes-326CE5?logo=kubernetes)](https://github.com/likhith0410/cicd-pipeline-boardgame)
[![Docker](https://img.shields.io/badge/Docker-Available-2496ED?logo=docker)](https://hub.docker.com/r/likhith0024/boardgame)

> **An end-to-end DevOps CI/CD pipeline built from scratch using Jenkins, Docker, Kubernetes, and AWS — implementing production-grade security scanning, artifact management, and real-time monitoring.**

---

## 🎯 Why I Built This

**The problem I wanted to solve:** Most teams deploy code manually — slow, error-prone, and inconsistent. I wanted to build a system that automates the entire delivery process with zero manual steps, built-in security, and full observability.

**What this project demonstrates:**
- Going from a code commit to a live Kubernetes deployment in under 12 minutes
- Industry-standard DevOps practices used by teams at scale
- Security-first thinking with dual vulnerability scanning at every stage

## 📊 Project At A Glance

| What It Does | Technologies | Key Metrics |
|--------------|--------------|-------------|
| Automates full software delivery lifecycle | 15+ DevOps tools | 13-stage pipeline |
| Code commit to production in 8–12 min | AWS, Kubernetes, Docker, Jenkins | 100% automated |
| Security scanning + monitoring built-in | Trivy, Prometheus, Grafana | Zero manual steps |

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Technology Stack](#-technology-stack)
- [Pipeline Stages](#-pipeline-stages)
- [Visual Journey](#-visual-journey-screenshots)
- [Key Features](#-key-features)
- [Challenges & Solutions](#-challenges--solutions)
- [Getting Started](#-getting-started)
- [Monitoring](#-monitoring--observability)
- [Lessons Learned](#-lessons-learned)
- [Future Enhancements](#-future-enhancements)

---

## 🎯 Overview

This project implements a **production-ready CI/CD pipeline** for a Java Spring Boot Board Game application. Every stage — from infrastructure provisioning to deployment and monitoring — is automated and documented with real screenshots from my own AWS environment.

---

## 📸 Visual Journey (Screenshots)

**Jenkins Tools Configuration**
![Tools Configuration](screenshots/phase6-tools-configured.png)
*JDK 17, Maven, and SonarQube Scanner configured*

---

### Pipeline Development

**First 3-Stage Pipeline**
![First Pipeline](screenshots/phase7-stage-view.png)
*Clone → Compile → Test stages working*

**SonarQube Integration**
![SonarQube Analysis](screenshots/phase8-sonarqube-results.png)
*Code quality metrics in SonarQube dashboard*

**Trivy Security Scanning**
![Trivy FS Report](screenshots/phase9-trivy-report.png)
*Filesystem vulnerability scan report*

**Maven Packaging**
![Stage View Success](screenshots/phase10-stage-view-success.png)
*JAR artifact successfully created*

**Nexus Deployment**
![Nexus Artifacts](screenshots/phase11-stage-view-nexus.png)
*Artifacts uploaded to Nexus repository*

---

### Containerization

**Docker Tool Configuration**
![Docker Tool Setup](screenshots/phase14-docker-tool-config.png)
*Docker configured in Jenkins*

**Docker Pipeline Stages**
![Docker Stages Success](screenshots/phase14-16-docker-stages-success.png)
*Build → Scan → Push Docker images*

**DockerHub Repository**
![DockerHub Images](screenshots/phase16-dockerhub-images.png)
*Multiple versioned images in DockerHub*

---

### Kubernetes Deployment

**AWS CLI Configuration**
![AWS CLI Config](screenshots/phase19-aws-cli-config.png)
*AWS tools configured for EKS management*

**Kubernetes Deployment YAML**
![Deployment YAML](screenshots/phase20-deployment-yaml.png)
*Kubernetes deployment configuration*

**Pipeline with EKS Stage**
![Pipeline EKS](screenshots/phase20-pipeline-eks-stage.png)
*Complete pipeline with Kubernetes deployment*

**All Stages Successful**
![Stage View Complete](screenshots/phase20-stage-view-success.png)
*13 stages completed successfully*

**Application Running on EKS**
![App Live](screenshots/phase20-app-running.png)
*Board Game application accessible via LoadBalancer*

---

### Automation & Monitoring

**GitHub Webhook Configuration**
![GitHub Webhook](screenshots/phase21-github-webhook.png)
*Automated build triggers on code push*

**Prometheus Metrics**
![Prometheus](screenshots/phase22-prometheus.png)
*Time-series metrics collection*

**Grafana Login**
![Grafana Login](screenshots/phase22-grafana-login.png)
*Monitoring dashboard interface*

**Prometheus Targets**
![Prometheus Targets](screenshots/phase24-prometheus-targets.png)
*Application endpoints being monitored*

**Grafana Dashboard**
![Grafana Dashboard](screenshots/phase24-grafana-dashboard.png)
*Real-time application metrics visualization*

**Complete Production Pipeline**
![Complete Pipeline](screenshots/phase25-complete-pipeline.png)
*All 13 stages of the production-ready pipeline*

---

### 📊 Project Statistics

| Metric | Value |
|--------|-------|
| **Total Phases** | 25 |
| **Pipeline Stages** | 13 |
| **Technologies Used** | 15+ |
| **AWS Resources** | 7 EC2 instances |
| **Build Time** | 8–12 minutes |
| **Deployment Target** | Kubernetes (EKS) |
| **Monitoring Stack** | Prometheus + Grafana |

### 🎓 What This Demonstrates

✅ **Infrastructure as Code** — Automated AWS provisioning with Terraform
✅ **Configuration Management** — Ansible for multi-server automation
✅ **Continuous Integration** — Automated build, test, and quality checks
✅ **Security First** — Dual vulnerability scanning (filesystem + container image)
✅ **Containerization** — Docker images with multi-tag versioning
✅ **Cloud Native Deployment** — Kubernetes on AWS EKS
✅ **Monitoring & Observability** — Real-time metrics with Prometheus and Grafana
✅ **Full Automation** — GitHub webhooks triggering end-to-end pipeline

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      DEVELOPER WORKFLOW                          │
│                                                                   │
│  Developer → Git Push → GitHub Webhook → Jenkins Pipeline        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                   CI/CD PIPELINE (13 Stages)                     │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 1. Clone Repository          → GitHub                    │   │
│  │ 2. Compile Code             → Maven                      │   │
│  │ 3. Run Tests                → JUnit                      │   │
│  │ 4. Code Quality Analysis    → SonarQube                  │   │
│  │ 5. Security Scan (FS)       → Trivy                      │   │
│  │ 6. Publish Security Report  → HTML                       │   │
│  │ 7. Package Application      → Maven (JAR)                │   │
│  │ 8. Deploy to Nexus          → Artifact Repository        │   │
│  │ 9. Build Docker Image       → Docker                     │   │
│  │ 10. Security Scan (Image)   → Trivy                      │   │
│  │ 11. Publish Image Report    → HTML                       │   │
│  │ 12. Push to Registry        → DockerHub                  │   │
│  │ 13. Deploy to Kubernetes    → AWS EKS                    │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    PRODUCTION ENVIRONMENT                        │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  AWS EKS Kubernetes Cluster                             │    │
│  │                                                           │    │
│  │  ┌──────────┐  ┌──────────┐                            │    │
│  │  │  Pod 1   │  │  Pod 2   │  ← Application Replicas    │    │
│  │  │  :8080   │  │  :8080   │                            │    │
│  │  └──────────┘  └──────────┘                            │    │
│  │        ↓              ↓                                  │    │
│  │  ┌───────────────────────┐                             │    │
│  │  │  LoadBalancer Service │  ← External Access          │    │
│  │  │  Port 80 → 8080       │                             │    │
│  │  └───────────────────────┘                             │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│              MONITORING & OBSERVABILITY STACK                    │
│                                                                   │
│  Prometheus (Metrics) → Grafana (Visualization)                  │
│  Blackbox Exporter (Health Checks) → Email Alerts               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 💻 Technology Stack

### Infrastructure & Cloud
- **AWS EC2** — Cloud compute instances (7 servers)
- **Terraform** — Infrastructure as Code for automated provisioning
- **Ansible** — Configuration management across multiple servers

### CI/CD Pipeline
- **Jenkins** — Core automation server running the 13-stage pipeline
- **GitHub** — Source code management
- **GitHub Webhooks** — Trigger builds automatically on every push

### Build & Quality
- **Maven** — Java build and dependency management
- **JDK 17** — Java Development Kit
- **JUnit** — Automated unit testing
- **SonarQube** — Static code analysis and quality gates

### Security
- **Trivy** — Vulnerability scanning at both filesystem and image level
- **AWS IAM** — Least-privilege access management

### Containerization
- **Docker** — Container runtime and image building
- **DockerHub** — Container image registry (`likhith0024/boardgame`)
- **Dockerfile** — Multi-stage build configuration

### Orchestration
- **Kubernetes** — Container orchestration
- **AWS EKS** — Managed Kubernetes on AWS (us-west-2)
- **kubectl / eksctl** — Kubernetes management CLIs

### Artifact Management
- **Nexus Repository** — Centralized Maven artifact storage

### Monitoring
- **Prometheus** — Metrics collection (15s scrape interval)
- **Grafana** — Visualization dashboards
- **Blackbox Exporter** — HTTP endpoint health monitoring

### Notifications
- **Jenkins Extended Email Plugin** — HTML build result emails via SMTP

---

## 🔄 Pipeline Stages

| Stage | Tool | Purpose | Duration |
|-------|------|---------|----------|
| **1. Clone Repository** | Git | Pull latest source code | ~10s |
| **2. Compile** | Maven | Compile Java source files | ~30s |
| **3. Test** | Maven + JUnit | Run unit tests | ~45s |
| **4. Code Quality** | SonarQube | Analyze code quality | ~1m |
| **5. FS Security Scan** | Trivy | Scan files for vulnerabilities | ~1m |
| **6. Publish FS Report** | HTML Publisher | Display scan results in Jenkins | ~5s |
| **7. Package** | Maven | Build JAR artifact | ~30s |
| **8. Deploy to Nexus** | Maven | Upload artifact to repository | ~20s |
| **9. Build Docker Image** | Docker | Containerize application | ~2m |
| **10. Image Security Scan** | Trivy | Scan container image | ~1m |
| **11. Publish Image Report** | HTML Publisher | Display image scan results | ~5s |
| **12. Push to DockerHub** | Docker | Publish image to registry | ~1m |
| **13. Deploy to EKS** | kubectl | Deploy to Kubernetes cluster | ~30s |

**Total Pipeline Duration:** ~8–12 minutes

---

## ✨ Key Features

### 🔒 Security
- Dual-layer scanning: filesystem scan before packaging + image scan before deployment
- Trivy detects CVEs with severity levels (CRITICAL, HIGH, MEDIUM, LOW)
- HTML reports embedded directly in Jenkins for easy review
- Jenkins credential store used for all sensitive values — nothing hardcoded

### 🚀 Automation
- GitHub Webhooks trigger builds on every push — no manual intervention
- SonarQube quality gates block poor-quality code from moving forward
- Email notifications on build success and failure with full HTML reports
- End-to-end: push code → tests → quality check → security scan → deploy

### 📦 Artifact Management
- Nexus stores SNAPSHOT and RELEASE JARs with version history
- Docker images tagged with both `latest` and build number
- Any previous build's artifact can be retrieved at any time

### ☸️ Cloud Native
- 2-replica Kubernetes pods with auto-healing on EKS
- AWS LoadBalancer for external traffic routing
- Multi-AZ deployment across us-west-2a and us-west-2b
- Zero-downtime rolling updates

### 📊 Monitoring
- Prometheus scrapes metrics every 15 seconds
- Grafana dashboards for real-time system health visibility
- Blackbox Exporter monitors HTTP endpoint availability
- Historical data retained for trend analysis

---

## 🛠️ Challenges & Solutions

### Infrastructure

#### ❌ Challenge 1: WSL Filesystem Issues
**Problem:** AWS CLI installation failed in `/mnt/c` (Windows mount)

**✅ Solution:** Work in Linux home directory
```bash
cd ~
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
```
**Lesson:** WSL has two filesystems — always use `~` for DevOps tooling, not `/mnt/c`.

---

#### ❌ Challenge 2: Hardcoded AMI IDs Failing
**Problem:** Terraform couldn't find AMI after region change.

**✅ Solution:** Dynamic AMI lookup
```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
  owners = ["099720109477"]
}
```
**Lesson:** AMI IDs are region-specific and get deprecated. Always use dynamic lookup.

---

#### ❌ Challenge 3: SSH Connection Timeout
**Problem:** Couldn't SSH into EC2 instance despite correct key.

**✅ Solution:** Add SSH inbound rule to Security Group (Port 22, 0.0.0.0/0)

**Lesson:** A correct key means nothing if port 22 is blocked at the security group level.

---

### Configuration Management

#### ❌ Challenge 4: Ansible Permission Denied
**Problem:** Private key inaccessible by Ansible.

**✅ Solution:**
```bash
scp -i key.pem key.pem ubuntu@ANSIBLE-IP:/home/ubuntu/
chmod 400 key.pem
```
**Lesson:** Use `scp` to transfer keys — never copy-paste private key content manually.

---

### Jenkins & Build

#### ❌ Challenge 5: Wrong Java Version Cached
**Problem:** Jenkins tool named `jdk-17` was actually running Java 8.

**✅ Solution:** Delete and recreate the JDK config in Jenkins → Tools, pull fresh from Adoptium.

**Lesson:** Jenkins tool names don't guarantee versions. Always verify with a test pipeline stage.

---

#### ❌ Challenge 6: Maven Compiler Target Mismatch
**Problem:** `invalid target release: 11` during Maven compile.

**✅ Solution:** Set JAVA_HOME explicitly in Jenkinsfile
```groovy
environment {
    JAVA_HOME = tool(name: 'jdk-17', type: 'hudson.model.JDK')
    PATH = "${JAVA_HOME}/bin:${env.PATH}"
}
```
**Lesson:** Maven reads `JAVA_HOME`, not Jenkins tool selection. Always set it explicitly.

---

### SonarQube

#### ❌ Challenge 7: Container Crashes on Start
**Problem:** `Elasticsearch bootstrap checks failed`

**✅ Solution:**
```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```
**Lesson:** SonarQube requires this kernel setting on every Linux host. Non-negotiable.

---

#### ❌ Challenge 8: SonarQube Keeps Stopping
**Problem:** Exiting with code 143 on t2.micro.

**✅ Solution:** Upgraded to t2.medium (minimum 4GB RAM required for SonarQube).

---

### Nexus

#### ❌ Challenge 9: Resource Contention
**Problem:** SonarQube and Nexus crashing each other on the same server.

**✅ Solution:** Moved to separate EC2 instances — one for SonarQube, one for Nexus.

---

#### ❌ Challenge 10: Maven Deployment Failing
**Problem:** Duplicate/malformed `pom.xml` distributionManagement config.

**✅ Solution:**
```xml
<distributionManagement>
  <repository>
    <id>maven-releases</id>
    <url>http://<NEXUS-IP>:8081/repository/maven-releases/</url>
  </repository>
  <snapshotRepository>
    <id>maven-snapshots</id>
    <url>http://<NEXUS-IP>:8081/repository/maven-snapshots/</url>
  </snapshotRepository>
</distributionManagement>
```
**Lesson:** The `<id>` in `settings.xml` must exactly match the `<id>` in `pom.xml`.

---

### Docker

#### ❌ Challenge 11: Access Denied Pushing to DockerHub
**Problem:** Image tag username didn't match login credentials.

**✅ Solution:**
```groovy
environment {
    DOCKER_IMAGE = "likhith0024/boardgame"
}
```
**Lesson:** Docker username must be consistent across login, image naming, and Jenkins credentials.

---

#### ❌ Challenge 12: Docker Socket Permission Denied
**Problem:** Jenkins couldn't run Docker commands.

**✅ Solution:**
```bash
sudo usermod -aG docker ubuntu
sudo chmod 666 /var/run/docker.sock
sudo systemctl restart jenkins
```

---

### Kubernetes

#### ❌ Challenge 13: AWS CLI Not Found in Pipeline
**✅ Solution:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
sudo systemctl restart jenkins
```

---

#### ❌ Challenge 14: kubectl Not Found
**✅ Solution:**
```bash
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

---

### Monitoring & Email

#### ❌ Challenge 15: Gmail SMTP Authentication Failures
**✅ Solution:** Generate a Gmail App Password (Security → 2FA → App Passwords) and use it in Jenkins — never your regular Gmail password.

---

#### ❌ Challenge 16: Prometheus YAML Indentation Error
**✅ Solution:** Fixed to strict 2-space indentation. YAML does not allow tabs.
```yaml
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

---

### Cost Management

#### ❌ Challenge 17: AWS Costs Continuing After Stopping Instances
**✅ Solution — correct teardown order:**
1. `eksctl delete cluster`
2. Terminate EC2 instances
3. Delete NAT Gateway (most expensive forgotten resource)
4. Release Elastic IPs
5. Delete Load Balancers and Target Groups
6. Clean Security Groups
7. Delete VPC

**Lesson:** Stopped ≠ Terminated. NAT Gateway keeps billing even when instances are stopped.

---

## 🚀 Getting Started

### Prerequisites
- AWS Account with billing enabled
- GitHub account
- Basic Linux CLI knowledge

### Quick Setup

1. **Clone the repository**
```bash
git clone https://github.com/likhith0410/cicd-pipeline-boardgame.git
cd cicd-pipeline-boardgame
```

2. **Configure AWS CLI**
```bash
aws configure
```

3. **Deploy Infrastructure**
```bash
cd terraform
terraform init
terraform plan
terraform apply
```

4. Follow the phase-by-phase documentation in sequence (Phase01 → Phase25)

---

## 📊 Monitoring & Observability

### Prometheus
- **Scrape Interval:** 15 seconds
- **Retention:** 15 days
- **Targets:** Prometheus self-monitoring, application via Blackbox Exporter, Kubernetes API

### Grafana
- **Dashboard Used:** Blackbox Exporter Dashboard (ID: 7587)
- **Tracks:** HTTP response times, target availability, response code distribution

### Blackbox Exporter
- HTTP 200 verification, response time tracking, SSL expiry, DNS resolution time

### Email Alerts
- Triggered on: build success/failure, deployment completion, security scan results
- Format: HTML emails with full build details and links

---

## 🎓 Lessons Learned

1. **Infrastructure as Code saves hours** — manual setup is not reproducible and breaks under pressure
2. **Security scanning must be automated** — manual checks don't scale across multiple daily deployments
3. **Kubernetes self-healing is real** — crashed pods recovered automatically during testing with zero manual action
4. **Set up monitoring early** — would have debugged issues much faster with metrics from day one
5. **Document every failure** — the Challenges section above came from real errors hit and solved during this build

### What I'd Do Differently
- Set up monitoring in Phase 1, not Phase 22
- Use Helm charts from the start for cleaner Kubernetes deployments
- Implement GitOps with ArgoCD for better deployment tracking
- Add AWS Budgets alerts from day one to catch cost surprises early

---

## 🔮 Future Enhancements

### Short Term
- [ ] Add Helm charts for Kubernetes deployments
- [ ] Blue-green deployment strategy
- [ ] Slack notifications alongside email
- [ ] Automated rollback on pipeline failure

### Medium Term
- [ ] GitOps with ArgoCD
- [ ] HashiCorp Vault for secrets management
- [ ] Automated UI testing with Selenium
- [ ] Multi-region AWS deployment

### Long Term
- [ ] Chaos engineering with Chaos Monkey
- [ ] Spot instance cost optimization
- [ ] Multi-cloud deployment (AWS + GCP)
- [ ] Distributed tracing for advanced observability

---

## 📚 References

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Trivy Security Scanner](https://aquasecurity.github.io/trivy/)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)
- [DevOps Roadmap](https://roadmap.sh/devops)