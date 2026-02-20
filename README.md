# Home Lab Security Infrastructure

A self-hosted, security-focused homelab running 20+ containerized 
services on a Linux server, managed via Docker Compose.

## Architecture
- **Reverse Proxy**: Traefik with automated Let's Encrypt TLS
- **Authentication**: Authentik SSO with 2FA
- **Secret Management**: Infisical
- **DNS & Ad Blocking**: AdGuard Home with wildcard subdomain routing
- **Remote Access**: Tailscale VPN (zero-trust)

## Services
- **Infrastructure**: Traefik, AdGuard, Authentik
- **Monitoring**: Prometheus, Grafana, cAdvisor, Uptime Kuma
- **Management**: Gitea, Portainer, Infisical
- **Applications**: Immich

## Security Highlights
- All services behind TLS with automatic certificate renewal
- Identity-based access control via SSO across all services
- Network segmentation and controlled port exposure
- Centralized secrets — no hardcoded credentials
