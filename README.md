# pv-parts

Spring Boot backend for the PV component advisor — paired with [pv-planner](https://github.com/wagner-io/pv-planner) (the production Python/Lambda app).

This repo is the Kubernetes/Java reimplementation: same domain, different runtime.

## Stack

- Java 21, Spring Boot 3.4
- Maven
- Multi-stage Dockerfile → multi-arch image (amd64 + arm64) on `ghcr.io/wagner-io/pv-advisor`
- GitHub Actions builds + pushes on every push to `main`

## Local run

```
mvn spring-boot:run
curl http://localhost:8080/api/health
```

## K8s

Manifests live in `deploy/`. Argo CD picks them up from the [k8s_eCommerce](https://github.com/wagner-io/k8s-eCommerce) cluster repo.
