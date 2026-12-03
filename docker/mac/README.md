# Mac Docker Desktop Environment

## System

- Hardware: MacBook Pro M1 Pro
- Architecture: ARM64
- OS: macOS
- Docker Engine: Docker Desktop
- Docker Compose: v2.40.3-desktop.1
- Docker Context: desktop-linux

## Purpose

Provide an independent local development and testing
environment for OpenC3-SpaceLab.

This environment is separate from the Ubuntu-SpaceLab
Docker Engine and its existing OpenC3 runtime.

## Project Directory

~/SpaceLab-Development

## Configuration

- compose.yaml: Docker Compose service definitions
- openc3-traefik/traefik.yaml: Traefik configuration

## Local-only Runtime Files

The following files may be required locally and must
never be committed to GitHub:

- .env
- .env.local
- cacert.pem
- openc3-redis/users.acl
- Private keys and certificates

A Git clone alone may not be sufficient to start
this environment. Required local configuration files
must be prepared separately.

## Docker Context

Use the desktop-linux context for local Docker operations.

Check the active context before running Docker commands:

docker context show

## Docker Commands

docker compose version
docker context ls
docker ps -a
docker images

Validate Compose configuration:

docker compose -f compose.yaml config --quiet

Review the configuration and prepare all required
local-only files before starting services.

## Security Guidelines

- Never commit credentials or private certificates.
- Keep local runtime files excluded through .gitignore.
- Review Compose configuration before execution.
- Do not confuse Mac Docker Desktop with Ubuntu Docker Engine.
- GitHub stores reviewed source code and documentation only.
