# Zero-Downtime Blue-Green Deployment Project

## Objective
To implement a robust, automated deployment strategy on Kubernetes that ensures zero-downtime releases and instant rollback capabilities.

## Technical Stack
- **Orchestration:** Kubernetes (Minikube)
- **Deployment Strategy:** Blue-Green
- **Namespace Isolation:** Used `prod-webapp` namespace for resource management.
- **Traffic Routing:** Managed via Kubernetes Service selectors.

## Deployment Workflow
1. **Blue Environment:** Initial stable version (Nginx 1.21).
2. **Green Environment:** Updated version (Nginx 1.25) deployed in parallel.
3. **Traffic Shift:** Performed a seamless switch using `kubectl patch` to route traffic to the green environment.

## Key Learnings
- Learned to manage production-grade environment isolation using Namespaces.
- Gained hands-on experience in troubleshooting pod connectivity and service routing.
- Successfully implemented a zero-downtime deployment strategy.