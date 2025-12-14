# Развертывание
## Предварительное условие
Необходим корректно настроенный yc, а также кластер с ingress-controller (я использую nginx-controller в yandex-cloud)
## Manifest
Развертывание через kubectl apply -f /путь_до_папки_manifests
## HELM
helm install my-release /путь-до/my-web-app -n production --create-namespace
