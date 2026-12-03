# Ubuntu Docker Engine Environment

## System

- VM: Ubuntu-SpaceLab
- OS: Ubuntu 26.04.1 LTS
- Architecture: ARM64 (aarch64)
- Docker Engine: Ubuntu VM Docker Engine
- OpenC3 COSMOS: v7.5.1

## Purpose

Operate the existing OpenC3 COSMOS satellite security lab.

## Existing OpenC3 Project

~/SpaceLab/openc3/cosmos-project

## Development Repository on Mac

~/SpaceLab-Development

GitHub:

https://github.com/changseop-blue/OpenC3-SpaceLab

## Remote Docker Management

The Ubuntu Docker Engine can be managed remotely
from the Mac using the Docker context named spacelab.

Example command from Mac:

docker --context spacelab ps

The spacelab context belongs to the Mac Docker CLI.
It does not need to exist inside Ubuntu.

## Important

- Preserve the existing OpenC3 COSMOS runtime.
- Do not delete or recreate existing containers or volumes.
- Do not publish .env files, tokens, private keys, or certificates.
- Store only reviewed and sanitized project files in GitHub.
- Ubuntu and Mac Docker Engines operate independently.
- Avoid destructive Docker Compose and volume operations.
