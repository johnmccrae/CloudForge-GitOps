# CloudForge-GitOps

Declarative Kubernetes deployment configuration and environment management for CloudForge.

## Purpose

This repository separates application development from deployment configuration, enabling independent release management, environment promotion, and GitOps reconciliation through Argo CD.

## Git Object Format

This repository intentionally uses SHA-1 due to a SHA-256 compatibility limitation encountered in Argo CD v3.6.7.

The primary CloudForge application repository continues to use SHA-256.

This compatibility concession is considered temporary technical debt and should be revisited when Argo CD supports SHA-256 repositories.

## Related Repository

https://github.com/johnmccrae/CloudForge
