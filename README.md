# DevOps Diploma — Kubernetes

Конфигурация Kubernetes для дипломного проекта Нетологии.

Проект развёрнут в Yandex Managed Service for Kubernetes.

## Репозитории проекта

- Infrastructure: https://github.com/pfccska777/devops-diplom-infrastructure-v2
- Application: https://github.com/pfccska777/devops-diplom-app-v2
- Kubernetes: https://github.com/pfccska777/devops-diplom-k8s-v2

## 1. Архитектура

В Kubernetes используются:

- Nginx — тестовое приложение.
- Traefik — Ingress Controller.
- Flux CD — автоматическая синхронизация с GitHub.
- Prometheus — сбор метрик.
- Grafana — визуализация метрик.
- Alertmanager — обработка оповещений.
- cert-manager — управление TLS-сертификатами.

Кластер состоит из трёх рабочих узлов Kubernetes.

## 2. Развёртывание приложения

Основные файлы:

- `deployment.yaml` — Deployment приложения.
- `service.yaml` — Service приложения.
- `ingress.yaml` — публикация через Traefik.
- `kustomization.yaml` — ресурсы, которыми управляет Flux.

Приложение использует образ:

`cr.yandex/crp8ni2f7tjdfkfar9co/diplom-nginx:v1.0.1`

Проверенный релиз: `v1.0.1`.

Публичный адрес:

http://84.252.129.44/

Для приложения настроены три реплики.

## 3. GitOps через Flux

Конфигурации Flux находятся в каталоге `flux/`.

Flux отслеживает ветку `main` Kubernetes-репозитория.

При изменении `deployment.yaml` Flux автоматически
применяет новую конфигурацию в Kubernetes.

Проверка:

```bash
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A
kubectl get gitrepositories.source.toolkit.fluxcd.io -A
```

Ожидаемое состояние: `READY=True`.

При создании релизного Git-тега в репозитории приложения
GitHub Actions обновляет образ в `deployment.yaml`.

После этого Flux выполняет синхронизацию, а Kubernetes
обновляет приложение.

## 4. Traefik

Ingress Controller установлен через Helm.

Конфигурации находятся в каталоге `traefik/`.

Публичный адрес Load Balancer:

`84.252.129.44`

Используются порты:

- HTTP: 80.
- HTTPS: 443.

Порт HTTPS настроен, однако действующий публичный
TLS-сертификат пока не выпущен.

Проверка:

```bash
kubectl get pods,svc -n ingress-traefik
kubectl get ingress -A
```

## 5. Мониторинг

Для мониторинга установлен Helm-чарт
`prometheus-community/kube-prometheus-stack`
версии `93.11.1`.

В состав входят:

- Prometheus.
- Grafana.
- Alertmanager.
- Kubernetes Exporters.

Конфигурации расположены в каталоге `monitoring/`.

Проверка:

```bash
kubectl get pods -n monitoring
```

### Grafana

Публичный адрес:

http://84.252.129.44/grafana/

В Grafana настроены дашборды Kubernetes с метриками
CPU, памяти и ресурсов кластера.

Для проверяющего создан отдельный пользователь
`diplom-viewer` с ролью `Viewer`.

Пароли в Git-репозитории не хранятся.

Для безопасного локального доступа:

```bash
kubectl -n monitoring port-forward \
  svc/monitoring-grafana 3000:80
```

После запуска:

http://127.0.0.1:3000/grafana/

### Постоянное хранилище Grafana

Данные Grafana хранятся на постоянном диске:

- PVC: `grafana-data`.
- StorageClass: `yc-network-hdd`.
- Размер: 10Gi.

Конфигурации:

- `monitoring/grafana-pvc.yaml`.
- `monitoring/grafana-persistence-values.yaml`.

PVC создаётся отдельно, а затем подключается
к Grafana через Helm.

### Prometheus

Локальный доступ:

```bash
kubectl -n monitoring port-forward \
  svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Адрес: http://127.0.0.1:9090

### Alertmanager

Локальный доступ:

```bash
kubectl -n monitoring port-forward \
  svc/monitoring-kube-prometheus-alertmanager 9093:9093
```

Адрес: http://127.0.0.1:9093

Prometheus и Alertmanager не опубликованы
для прямого доступа из интернета.

## 6. cert-manager

cert-manager установлен через Helm.

Используются образы из Yandex Container Registry.

Конфигурация: `cert-manager/values.yaml`.

Проверка выпуска сертификата Let's Encrypt
через HTTP-01 завершилась ошибкой внешней доступности.

Поэтому публичный HTTPS пока не используется.

## 7. Проверка состояния

Рабочие узлы:

```bash
kubectl get nodes -o wide
```

Приложение:

```bash
kubectl get deployment,svc,ingress
```

Мониторинг:

```bash
kubectl get pods -n monitoring
kubectl get pvc -n monitoring
```

Flux:

```bash
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A
```

## 8. Результаты диплома

Скриншоты Kubernetes, мониторинга,
автоматического развёртывания и CI/CD
находятся в репозитории инфраструктуры:

https://github.com/pfccska777/devops-diplom-infrastructure-v2/tree/main/screenshots

Публичная доступность сервисов может зависеть
от сети, из которой выполняется проверка.

Создание и использование ресурсов Yandex Cloud
может приводить к дополнительным расходам.
