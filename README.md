# Hi, I'm Jaime 👋

**DevOps / Cloud engineer.** I build delivery pipelines, AWS infrastructure and recovery tooling, and I write down exactly what has been run and what hasn't. 3 years of freelance DevOps and cloud consulting (part-time), and co-founder and technical lead of **FutIn** (formerly Juega App), a product I built and operate on AWS. Based in Managua, Nicaragua · open to remote roles across Latin America.

## Currently: FutIn (formerly Juega App)

A free iOS, Android and web app for organizing pickup football. I own its infrastructure, delivery pipeline, monitoring and backups, which is the work I want to do, as well as its development; my partner owns marketing and sales. The dev environment is **live on AWS** for testing and demos (since 2026-12-14 it is set to pause itself when idle and wake from a private link; applied, and it paused itself once on 2026-12-14), and production went live at **futin.app** on 2026-12-10 holding the closed test's accounts copied from dev; the Google Play closed-test build points at production. Both run on infrastructure I created and configured myself. The Android app is in Google Play's closed test with 12 testers (since 2026-12-11), and the iPhone app waits for Apple's App Review (submitted, not approved, as of 2026-12-30); neither store has published it. The source is private because the app is headed to the App Store and Google Play; the architecture, decisions and measurements are public in the portfolio: **[FutIn evidence, drill results and what CI caught →](https://github.com/Joxejaime/devops-portfolio/blob/main/showcase/4-fut-in.md)**

- **Infrastructure as code:** Terraform for the VPC, server, registry, buckets, alarms, budget and cost monitor, applied through a GitHub Actions pipeline (plan on every push, manual apply in a protected environment); CloudTrail and an external access analyzer watch the AWS account, six error-budget alarms were added on 2026-11-30, production was applied on 2026-12-10, and applies on 2026-12-14 set dev to pause itself when idle (Checkov: 594 checks passed, 0 failed, 87 skipped with a written reason). The next step up (ECS Fargate, load balancer and RDS) was rehearsed once on dev (backup loaded into RDS, 19 tables matching) and is kept switched off.
- **Keyless delivery:** every push is tested, scanned and deployed by GitHub Actions through OIDC and SSM, with no stored cloud keys and no SSH.
- **Operations:** SLOs, runbooks, game days, 20 CloudWatch alarms across dev and production (all OK on 2026-12-20), including an uptime probe (`app-down`, which fired only on production's own bring-up on 2026-12-10, never for an outage that affected users) and twelve error-budget burn alarms (deployed, not yet fired), and a nightly backup that is restored into a scratch database and verified before it is uploaded: on 2026-12-20, all 26 nights still in S3 on dev and 10 of 10 on production pass.
- **Measured over 7 days on AWS (to 2026-12-13), dev and production:** production 100% healthy on a Route 53 check since 2026-12-11 (dev 99.98%), 0 host failures, about 3.5% average CPU, 4,584 requests with 0 server errors and 97.5% under 250 ms, a verified backup every night, and $17.30 of usage in 33 days (about $0.52 a day, about $0.98 with both servers), all covered by AWS credits. The next week was quieter: 1,109 requests, 0 server errors, 98.4% under 250 ms. Production had 20 accounts and 9 matches on 2026-12-14.
- **Drilled on the real server (2026-11-30):** I stopped the API on purpose; the `app-down` alarm fired after 8 min 6 s and the site was back about 5 s after I restarted it, with no data lost. Since 2026-12-21 production checks every minute and alarms on one failed check (with a retry 5 s later); the new detection time is not measured yet. A read-only load test sent about 113,000 requests with 0 errors and a p99 of 25 ms.
- **Lost dev server, rebuilt four times on AWS (2026-12-21):** I terminated the dev server and rebuilt it, before and after fixes, once with scripts and once with an Ansible runbook each time. Before the fixes: scripts 15:32, Ansible 36:34 (2 manual restores). After: scripts 12:52, Ansible 7:50, with no manual fix. [The four runs →](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/02-aws-terraform-platform/docs/futin-drill-2026-12-21.md)
- **Restore drill on production (2026-12-14):** the newest backup, downloaded from S3, restored into a scratch database with exact row counts matching for 19 tables, in 2 s; live data untouched.
- **Tests in CI (2026-12-30, version 0.9.2, now in production):** 364 API and 230 mobile tests, plus hadolint, gitleaks and a Trivy image gate on every change.
- **Security audit and pen test (2026-12-08):** four findings fixed, including a race that could leave a group with two owners; then 119 of 119 attacks blocked with 0 server errors, against the production stack on a development PC (not AWS).

## DevOps & Cloud portfolio

**[devops-portfolio →](https://github.com/Joxejaime/devops-portfolio)**: eight components in three projects, each with tests, diagrams and its own CI pipeline. The latest run of every pipeline passes, and every page lists what is proven and what is not.

| Project | What it shows |
|---|---|
| **Delivery platform** | A pipeline that refuses to ship a vulnerable image (Trivy, SBOM, cosign) and scans the full git history for secrets, AWS infrastructure in Terraform deployed with no stored cloud keys (GitHub OIDC; the VPC module, bootstrap and deploy role are applied in FutIn), GitOps promotion by pull request, and error-budget SLO alerting with runbooks |
| **Reliability and recovery** | An LLM gateway that keeps serving through a provider outage, an SRE lab that turns SLOs into alert rules and rehearses failure, and a disaster-recovery autopilot that restores PostgreSQL from verified snapshots |
| **Developer platform** | `platformctl`: one command scaffolds a production-shaped service that already passes every policy guardrail |

**Newest evidence (to 2026-12-28):** [real alerts that start a database recovery](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/08-disaster-recovery-autopilot/README.md#real-alerts-start-the-recovery): data back and checked 85 s after the loss, in one run on GitHub · [the pipeline ported to GitLab CI](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/01-secure-cicd-pipeline/README.md#verification-status), where all 6 gate jobs passed on GitLab.com on 2026-12-22 (its signing job has not run yet) · [the dev server lost and rebuilt four times](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/02-aws-terraform-platform/docs/futin-drill-2026-12-21.md), scripts against Ansible · [a chaos-test failure traced to the test client's network path, not the service](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/07-sre-reliability-lab/README.md#on-aws) · [an SLO report on a week of FutIn's real traffic](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/07-sre-reliability-lab/reports/futin-slo-2026-12-07_13.md), including two gaps it found in my own alarms · [the recovery tool tested against a real postmortem](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/08-disaster-recovery-autopilot/postmortems/evaluations/futin-2026-12-10.md), misses included · [four decision records](https://github.com/Joxejaime/devops-portfolio/blob/main/showcase/decisions/README.md) and a [capacity and cost model](https://github.com/Joxejaime/devops-portfolio/blob/main/showcase/capacity-and-cost.md) · the first GitOps promotion opened by its own workflow, [#141](https://github.com/Joxejaime/devops-portfolio/pull/141).

## Stack

`AWS` · `Terraform` · `Ansible` · `GitHub Actions` · `Docker` · `Kubernetes` · `Argo CD` · `Prometheus` · `OpenTelemetry Collector` · `Grafana` · `PostgreSQL` · `Python` · `TypeScript`

## Honest status

Proven and running: the FutIn dev and production deployments on AWS, its CI and keyless deploy, its alarms and verified backups, and CI on all eight portfolio components. **Not yet proven:** an Argo CD sync on a persistent cluster (it syncs on a throwaway kind cluster in CI), a burn-rate alarm firing on real traffic (twelve are deployed), production under a larger group of users (the FutIn production environment is applied and deploying from `main`, the Play closed-test build points at it, and it served 1,941 requests in its first four days), request-level numbers at real scale (1,109 requests in the week to 2026-12-19 across both environments), the app on iPhone, and a public store release. The rest is in the portfolio's [open gaps](https://github.com/Joxejaime/devops-portfolio/blob/main/projects/00-start-here/docs/OPEN-GAPS.md), with what would prove each one.

The work is built with Claude Code under my review and control: I decide what is built, review every change, run and debug it, and own the security decisions.

## Looking for

Remote **DevOps, Cloud / AWS, Platform or Infrastructure engineering, and SRE** roles across Latin America.

## Contact

[LinkedIn](https://www.linkedin.com/in/jaime-castillo-araujo) · [castilloajosejaime@gmail.com](mailto:castilloajosejaime@gmail.com)
