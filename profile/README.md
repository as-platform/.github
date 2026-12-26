# as-platform

🇷🇺 [Русская версия](README_RUS.md)

A home developer platform (Platform Engineering) on K3s. One GitHub organization, one dev environment, two nodes.

Nodes:

- Dell Optiplex 3060 Micro (i3-8100T, 16 GB RAM, 256 GB M.2 NVMe) — k3s server
- Dell Optiplex 5060 Micro (i5-8500T, 16 GB RAM, 256 GB M.2 NVMe) — k3s agent

The idea: a developer picks a template in Backstage, and the platform creates a repository, wires up CI/CD and security, builds a signed image and rolls it out through GitOps.

## Architecture

![Cluster architecture: GitHub, K3s cluster components and two nodes](assets/cluster-architecture.png)

## How it works

![Delivery flow: eight steps from a Backstage template to a deploy by Argo CD](assets/delivery-flow.png)

1. In Backstage you choose a template (a Go or Python backend, a React frontend or a monorepo), a name, an owner and whether to deploy to dev.
2. A service repository is created with workflows from `ci-templates`, plus a pull request to `k3s` with `apps/<name>/`.
3. A push triggers CI on an ephemeral runner: tests, security, a build on golden images, push to Zot, signing.
4. `deploy-bump` changes `image.tag` in `k3s/apps/<name>/values.yaml`, Argo CD syncs, and Backstage shows the status.

## Stack

- **Orchestration:** K3s, Traefik, cert-manager with an internal CA
- **GitOps:** Argo CD (app-of-apps, ApplicationSet), OpenBao, External Secrets Operator
- **CI/CD:** GitHub Actions, reusable actions, self-hosted runners on KEDA with scale-to-zero
- **Supply chain:** Zot registry, cosign signing, SBOM, rootless builds with buildah
- **Security scanning:** gitleaks, kics, checkov and trivy run from own signed images by a reusable workflow, on the home runner without docker
- **Hosts:** Ansible
- **Remote access:** Tailscale subnet router
- **Portal:** Backstage

## Repositories

| Repository                                                                  | Purpose                                                                       | Status           |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ---------------- |
| [`k3s`](https://github.com/as-platform/k3s)                                 | Cluster GitOps repository: Argo CD, bootstrap, infra, apps                    | working          |
| [`homelab-infra`](https://github.com/as-platform/homelab-infra)             | Ansible roles for the hosts                                                   | working          |
| [`ci-templates`](https://github.com/as-platform/ci-templates)               | Reusable CI actions                                                           | working          |
| [`backstage`](https://github.com/as-platform/backstage)                     | Developer portal                                                              | working          |
| [`backstage-templates`](https://github.com/as-platform/backstage-templates) | Repository templates and skeletons                                            | working          |
| [`security-pipeline`](https://github.com/as-platform/security-pipeline)     | Reusable workflow: secrets, IaC, dependency and image scans, quality gate     | working          |
| `golden-images`                                                             | Base images and scanner images: cosign, SBOM, rootless buildah, hadolint      | working, private |
| `helm-charts`                                                               | Shared Helm chart `app`: Deployment, Service, Ingress, ScaledObject with cron | working, private |

`golden-images` and `helm-charts` are private on purpose: their CI runs on the home runner and pushes to a private registry.
