# Crimson Hunter — SentrinelNet

> *Part of the SentrinelNet platform — an agentic security operations blueprint by [Xtrinel](https://xtrinel.com).*

![Hero illustration](../sentrinelnet-frontend/sentrinelnet-frontend/public/icons/crimson-hunter-sentrinel.svg) <!-- local reference only; asset lives in the sentrinelnet-frontend repo -->

## Role
Crimson Hunter is the web-facing static application security testing (SAST) engine, analyzing source code for vulnerabilities and providing developer-friendly remediation guidance.

## What Crimson Hunter Does
Crimson Hunter was the web-facing static application security testing engine. Crimson Hunter analyzed source code for security vulnerabilities including injection flaws, insecure dependencies, secrets in code, and misconfigured security headers. It was designed to surface findings in a developer-friendly format, with remediation guidance attached to each finding rather than raw CVE dumps.

Unlike traditional SAST tools that overwhelm developers with noisy, context-free alerts, Crimson Hunter prioritized actionable output. Each finding included a severity rating, the exact code location, an explanation of the risk, and a suggested fix — making it possible for developers to resolve issues without switching to a separate security console or waiting for a security team review.

Crimson Hunter integrated with the broader SentrinelNet platform through Indigo Overseer for automated response workflows and Spectral for CLI-driven scan orchestration, enabling continuous security analysis within CI/CD pipelines.

## Status
This repository represents the architectural blueprint for Crimson Hunter as originally designed for the SentrinelNet platform. The code has been archived. The SentrinelNet hero system has been carried forward into [Xtrinel](https://xtrinel.com) and its flagship product [VAAST](https://xtrinel.com/vaast).

## SentrinelNet Platform
SentrinelNet was a developer-first agentic security operations platform. Each hero represented a distinct layer of the security workflow:

| Hero | Role |
|------|------|
| Yellow Arbiter | Auth & RBAC gateway |
| Emerald Vaultkeeper | PII detection & compliance scanning |
| Crimson Hunter | Web-facing SAST engine |
| Indigo Overseer | SOAR orchestration |
| Blue Guardian | SIEM (lite & production) |
| Silver Auditor | Document compliance auditing |
| Spectral | CLI orchestrator across all heroes |
| Blaze Enforcer | Browser extension integration layer |
