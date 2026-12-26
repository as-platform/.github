# as-platform

🇬🇧 [English version](README.md)

Домашняя платформа для разработчиков (Platform Engineering) на K3s. Одна организация GitHub, один dev-контур, две ноды.

Узлы:

- Dell Optiplex 3060 Micro (i3-8100T, 16 GB RAM, 256 GB M.2 NVMe) — k3s server
- Dell Optiplex 5060 Micro (i5-8500T, 16 GB RAM, 256 GB M.2 NVMe) — k3s agent

Идея: разработчик выбирает шаблон в Backstage, а платформа создаёт репозиторий, подключает CI/CD и security, собирает подписанный образ и выкатывает его через GitOps.

## Архитектура

![Архитектура кластера: GitHub, компоненты K3s-кластера и две ноды](assets/cluster-architecture-ru.png)

## Как это работает

![Путь доставки: восемь шагов от шаблона в Backstage до деплоя через Argo CD](assets/delivery-flow-ru.png)

1. В Backstage выбираются шаблон (бэкенд на Go или Python, фронтенд на React или монорепо), имя, владелец и деплой в dev.
2. Создаётся репозиторий сервиса с workflow из `ci-templates` и pull request в `k3s` с `apps/<name>/`.
3. Push запускает CI на эфемерном раннере: тесты, security, сборка на golden-образах, push в Zot, подпись.
4. `deploy-bump` меняет `image.tag` в `k3s/apps/<name>/values.yaml`, Argo CD синхронизирует, Backstage показывает статус.

## Стек

- **Оркестрация:** K3s, Traefik, cert-manager с внутренним CA
- **GitOps:** Argo CD (app-of-apps, ApplicationSet), OpenBao, External Secrets Operator
- **CI/CD:** GitHub Actions, переиспользуемые actions, self-hosted раннеры на KEDA со scale-to-zero
- **Supply chain:** реестр Zot, подпись cosign, SBOM, rootless-сборка через buildah
- **Сканирование безопасности:** gitleaks, kics, checkov и trivy запускаются из собственных подписанных образов reusable workflow на домашнем раннере без docker
- **Хосты:** Ansible
- **Удалённый доступ:** subnet router Tailscale
- **Портал:** Backstage

## Репозитории

| Репозиторий                                                                 | Назначение                                                               | Статус              |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------- |
| [`k3s`](https://github.com/as-platform/k3s)                                 | GitOps-репозиторий кластера: Argo CD, bootstrap, infra, apps             | работает            |
| [`homelab-infra`](https://github.com/as-platform/homelab-infra)             | Ansible-роли для хостов                                                  | работает            |
| [`ci-templates`](https://github.com/as-platform/ci-templates)               | Переиспользуемые CI-actions                                              | работает            |
| [`backstage`](https://github.com/as-platform/backstage)                     | Портал разработчика                                                      | работает            |
| [`backstage-templates`](https://github.com/as-platform/backstage-templates) | Шаблоны репозиториев и skeletons                                         | работает            |
| [`security-pipeline`](https://github.com/as-platform/security-pipeline)     | Reusable workflow: сканы секретов, IaC, зависимостей и образов, гейт     | работает            |
| `golden-images`                                                             | Базовые образы и образы сканеров: cosign, SBOM, rootless buildah, hadolint | работает, приватный |
| `helm-charts`                                                               | Общий Helm-чарт `app`: Deployment, Service, Ingress, ScaledObject с cron | работает, приватный |

`golden-images` и `helm-charts` закрыты намеренно: их CI работает на домашнем раннере и пушит в закрытый реестр.
