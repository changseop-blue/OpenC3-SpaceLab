# OpenC3-SpaceLab

Satellite Security Integration Lab based on OpenC3 COSMOS.

## 1. Project Overview

This project develops an integrated satellite security
monitoring and analysis laboratory using OpenC3 COSMOS.

The main objective is to study satellite telemetry monitoring,
command processing, network security monitoring,
SIEM integration, and AI-based anomaly detection.

## 2. System Architecture

The laboratory uses two independent Docker environments.

### MacBook Pro M1 Pro
- macOS
- Apple Silicon ARM64
- VMware Fusion
- Docker Desktop
- GitHub repository management
- Local development and testing

### Ubuntu-SpaceLab VM
- Ubuntu 26.04.1 LTS
- ARM64 (aarch64)
- Docker Engine
- Docker Compose
- OpenC3 COSMOS 7.5.1

### Architecture Principles
- Mac Docker Desktop and Ubuntu Docker Engine operate independently.
- GitHub manages reviewed source code and documentation.
- Ubuntu maintains the existing OpenC3 COSMOS runtime.
- Mac Docker Desktop is used for separate development and testing.
- Runtime data and sensitive credentials are excluded from GitHub.

## 3. Project Structure

```text
OpenC3-SpaceLab/
├── docker/
│   ├── mac/
│   │   └── README.md
│   └── ubuntu/
│       └── README.md
├── openc3/
├── security/
│   ├── ai-detection/
│   ├── suricata/
│   └── wazuh/
├── docs/
├── reports/
├── screenshots/
├── scripts/
├── .gitignore
└── README.md
```

## 4. Security Components

| Component | Purpose |
|---|---|
| OpenC3 COSMOS | Satellite telemetry and command monitoring |
| Suricata | Network intrusion detection |
| Wazuh | Security event monitoring and SIEM |
| Python | Security data processing |
| AI Anomaly Detection | Abnormal telemetry and event analysis |

## 5. Development Roadmap

1. OpenC3 COSMOS environment documentation
2. Satellite telemetry monitoring practice
3. Network security monitoring with Suricata
4. Wazuh SIEM integration
5. Python-based security data analysis
6. AI-based anomaly detection
7. Integrated satellite security monitoring

## 6. Security Guidelines

- Never publish `.env` files or access tokens.
- Never publish private keys or certificates.
- Exclude passwords and sensitive connection information.
- Review files before committing and pushing to GitHub.
- Preserve the existing Ubuntu OpenC3 runtime and its data.

## 7. Repository

https://github.com/changseop-blue/OpenC3-SpaceLab
