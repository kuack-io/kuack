# Kuack

Umbrella public repository for the Kuack project: a Virtual Kubelet provider that transforms browsers into Kubernetes worker nodes to execute WebAssembly (WASM) workloads using multi-arch OCI images.

## Key Paths

- `README.md` - Project overview, quickstart, pod manifests, container2wasm examples, ecosystem links, and roadmap.
- `CONTRIBUTING.md` - Contributor overview pointing to `devspace` and `e2e`.
- `static/` - Logo and architecture diagrams referenced by `README.md` and the organization profile.

## Cross-Repo Expectations

- Keep quickstart commands, Helm chart references, and pod scheduling examples aligned with `../helm`, `../checker`, `../c2w-examples`, and `../docs`.
- Standard pod scheduling contract:
  - Node label: `kuack.io/node-type: kuack-node`
  - Toleration: key `kuack.io/provider`, operator `Equal`, value `kuack`, effect `NoSchedule`
  - Fallback scheduling: omit hard `nodeSelector` and use preferred `nodeAffinity` on `kuack.io/node-type In [kuack-node]`.
- Keep known runtime caveats accurate (for example, `kubectl logs` does not work on K3s because of remotedialer tunneling, and WASI env vars are capped by `IOV_MAX = 1024`).

## Conventions

- Commits follow Conventional Commits (`commitlint` via `.pre-commit-config.yaml`, with `gitleaks` secret scanning).
- This repo holds project-level docs and assets only; component code lives in the sibling repositories below.

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart (this repo) | `.` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
