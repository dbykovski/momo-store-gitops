# 🧩 momo-store-gitops

**momo-store-gitops** — GitOps-репозиторий проекта **Momo Store**.  
Содержит Helm-чарты, манифесты, мониторинг и конфигурацию системных компонентов  
для Kubernetes-кластера в **Яндекс Облаке**.

---

## ☸️ GitOps-подход

Репозиторий является **источником истины** для состояния кластера.  
Деплой и обновления выполняются вручную через **GitLab CI**,  
а в дальнейшем планируется внедрение **ArgoCD** для автоматической синхронизации состояния кластера.

> **GitOps:** Helm + GitLab CI  
> *(дальнейшие доработки — внедрение ArgoCD для авто-синхронизации состояния кластера с этим репозиторием)*

---

## 🧠 Архитектура GitOps-потока

```text
┌──────────────────────────┐
│      Разработчик         │
│ pushes code в momo-store │
└────────────┬─────────────┘
             │
             ▼
     GitLab CI/CD (momo-store)
 ┌───────────────────────────────┐
 │ 1. Тестирование кода          │
 │ 2. Анализ кода в SonarQube    │
 │ 3. Сборка Docker-образов      │
 │ 4. Публикация образов         │
 │    → GitLab Container Registry│
 │ 5. Обновление                 │
 │     GitOps-репозитория        │
 │     (Helm values)             │
 │ 6. Уведомление в Telegram     │
 └────────────┬──────────────────┘
              │
              ▼
      GitLab CI/CD (momo-store-gitops)
 ┌────────────────────────────────────┐
 │ 1. Пакуется Helm-чарт momo-chart   │
 │    Отправка чарта → Nexus          │
 │ 2. helm upgrade/install momo-store │
 │    → Kubernetes cluster            │
 │    Обновление релиза приложения    │
 └──────────────────┬─────────────────┘
                    │
                    ▼
            🔔 Telegram Notifications
        ┌──────────────────────────────┐
        │ GitLab CI → релизы           │
        │ Alertmanager → алерты        │
        └──────────────────────────────┘
````

📄 **Резюме процесса:**

1. **momo-store** — код приложения → сборка, тестирование, публикация Docker-образов.
2. **momo-store-gitops** — деплой Helm-чартов и управление релизами.
3. **momo-store-infrastructure** — создаёт сеть и кластер один раз перед стартом.
4. **Monitoring stack** собирает метрики и уведомляет о событиях в Telegram.

---

### 🧱 Состав установленного стека в Kubernetes

| Компонент                         | Назначение                                         |
| --------------------------------- | -------------------------------------------------- |
| **ingress-nginx**                 | Внешний входной контроллер (L7 LB Yandex Cloud)    |
| **momo-store (frontend+backend)** | Основное приложение                                |
| **cert-manager**                  | Автоматическая выдача и продление TLS-сертификатов |
| **Grafana**                       | Визуализация метрик                                |
| **Prometheus**                    | Сбор метрик                                        |
| **Alertmanager**                  | Оповещения по событиям и инцидентам                |
| **VPA**                           | Автоматическая подстройка ресурсов под нагрузку    |

---

## 📦 Структура репозитория

```bash
momo-store-gitops/
├── momo-chart/             # Helm-чарты фронтенда и бэкенда (momo-store)
├── monitoring-tools/       # Чарты Grafana, Prometheus, Alertmanager
├── service-account.yaml    # Сервисный аккаунт для GitLab CI/CD
├── .gitlab-ci.yml          # Пайплайн деплоя
````

---

## 🧱 Компоненты, развёртываемые через Helm

| Компонент         | Назначение                                                                |
| ----------------- | ------------------------------------------------------------------------- |
| **ingress-nginx** | Ingress-контроллер, публикация сервисов наружу через L7 LB в Yandex Cloud |
| **momo-store**    | Деплой фронтенда и бэкенда                                                |
| **cert-manager**  | Автоматическая выдача TLS-сертификатов (`momo.dbykovski.ru`)              |
| **Grafana**       | Визуализация метрик                                                       |
| **Prometheus**    | Сбор метрик                                                               |
| **Alertmanager**  | Алерты по метрикам                                                        |
| **VPA**           | Автоматическая настройка ресурсов контейнеров                             |

---

## 🔐 Подготовка доступа из GitLab к кластеру Kubernetes

Для работы пайплайнов и деплоя необходимо добавить два секрета
в **GitLab CI/CD Variables** проекта `momo-store-gitops`:

| Переменная           | Назначение                                                                         |
| -------------------- | ---------------------------------------------------------------------------------- |
| `KUBECONFIG`         | Содержимое kubeconfig-файла для доступа к кластеру                                 |
| `DOCKER_CONFIG_JSON` | Содержимое файла `~/.docker/config.json` (авторизация в GitLab Container Registry) |

---

## ⚙️ Настройка подключения к кластеру

### Получаем ID кластера

```bash
yc managed-kubernetes cluster list
```

### Подключаемся к кластеру

```bash
CLUSTER_ID=<ID_кластера>
yc managed-kubernetes cluster get-credentials --id $CLUSTER_ID --external
kubectl cluster-info
```

### Создаём сервисный аккаунт и получаем токен

```bash
kubectl apply -f service-account.yaml

SA_SECRET=$(kubectl -n kube-system get secret | grep admin-user-token | awk '{print $1}')
SA_TOKEN=$(kubectl -n kube-system get secret $SA_SECRET -o jsonpath='{.data.token}' | base64 --decode)
```

### Извлекаем CA и endpoint кластера

```bash
kubectl -n kube-system get secret $SA_SECRET -o jsonpath='{.data.ca\.crt}' | base64 --decode > ca.crt
MASTER_ENDPOINT=$(yc managed-kubernetes cluster get --id $CLUSTER_ID --format json | jq -r '.master.endpoints.external_v4.endpoint')
```

### Собираем переносимый kubeconfig

```bash
kubectl config set-cluster momo-k8s \
  --server=$MASTER_ENDPOINT \
  --certificate-authority=ca.crt \
  --embed-certs=true \
  --kubeconfig=kubeconfig.yaml

kubectl config set-credentials admin-user \
  --token=$SA_TOKEN \
  --kubeconfig=kubeconfig.yaml

kubectl config set-context momo-context \
  --cluster=momo-k8s \
  --user=admin-user \
  --kubeconfig=kubeconfig.yaml

kubectl config use-context momo-context --kubeconfig=kubeconfig.yaml
```

📦 После генерации файла `kubeconfig.yaml` — добавьте его содержимое
в **GitLab CI/CD Variables** → переменная `KUBECONFIG`.

---

## 🐳 Настройка доступа к GitLab Registry

1. Создайте **Deploy Token** с правом `read_registry` в настройках проекта **GitLab**.
2. Выполните вход в реестр:

   ```bash
   docker login gitlab.praktikum-services.ru:5050 \
     -u "gitlab+deploy-token-XXX" \
     -p "<your-token>"
   ```
3. Скопируйте содержимое файла:

   ```bash
   cat ~/.docker/config.json
   ```
4. Закодируйте его содержимое в Base64

   ```bash
   cat ~/.docker/config.json | base64 -w 0
   ```
5. Добавьте полученные данные как переменную `DOCKER_CONFIG_JSON`
   в **GitLab CI/CD Variables** проекта `momo-store-gitops`.

---

## 🌐 Установка системных компонентов Kubernetes

### 🌍 Ingress Controller

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/yandex-load-balancer-type"=external
```

### 🔐 cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true \
  --atomic
```

### ⚙️ Vertical Pod Autoscaler (VPA)

```bash
helm repo add fairwinds-stable https://charts.fairwinds.com/stable
helm repo update

helm upgrade --install vpa fairwinds-stable/vpa \
  --namespace kube-system --atomic
```

### 📈 Мониторинг и алертинг

```bash
helm upgrade --install grafana grafana \
  --namespace monitoring --create-namespace --atomic

helm upgrade --install prometheus prometheus \
  --namespace monitoring --create-namespace --atomic

helm upgrade --install alertmanager alertmanager \
  --namespace monitoring --create-namespace --atomic
```

📊 **Дашборды:**

* Grafana → [http://momo-store-grafana.momo.dbykovski.ru/](http://momo-store-grafana.momo.dbykovski.ru/) (`user/user`)
* Prometheus → [http://momo-store-monitoring.momo.dbykovski.ru/](http://momo-store-monitoring.momo.dbykovski.ru/)
* Alertmanager → [http://momo-store-alertmanager.momo.dbykovski.ru/](http://momo-store-alertmanager.momo.dbykovski.ru/)

---

## 🚀 Деплой приложения через GitLab

### 🧩 Логика пайплайна

Пайплайн запускается **вручную** из интерфейса GitLab
и состоит из двух этапов — `release` и `deploy`.

#### 🏗️ Этап release — упаковка Helm-чарта и загрузка в Nexus

```yaml
upload-helm:
  stage: release
  image: lwolf/helm-kubectl-docker:v1.21.1-v3.6.0
  script:
    - cd momo-chart
    - helm package --version "$VERSION" .
    - helm cm-push "./momo-store-${VERSION}.tgz" my-nexus
```

---

### 📦 Nexus Helm Repository

Helm-чарты проекта публикуются в приватный репозиторий **Nexus**:

🔗 **[http://nexus.praktikum-services.tech/repository/std-ext-019-01-helm/](http://nexus.praktikum-services.tech/repository/std-ext-019-01-helm/)**

Используется в пайплайне `momo-store-gitops` для:

* загрузки пакованных Helm-чартов (`helm cm-push`);
* установки и обновления приложения (`helm upgrade --install momo-store my-nexus/momo-store`).

> 💡 Доступ осуществляется через переменные `NEXUS_REPO_USER`, `NEXUS_REPO_PASS`, `NEXUS_REPO_HELM_URL`.

---

#### 🚢 Этап deploy — установка/обновление в кластере

```yaml
deploy-helm:
  stage: deploy
  image: lwolf/helm-kubectl-docker:v1.21.1-v3.6.0
  before_script:
    - mkdir -p $HOME/.kube
    - printf '%s' "$KUBE_CONFIG" > "$HOME/.kube/config"
    - chmod 600 $HOME/.kube/config
  script:
    - helm repo add my-nexus "$NEXUS_REPO_HELM_URL"
    - helm repo update
    - >
      helm upgrade --install momo-store my-nexus/momo-store
      --namespace momo-store
      --create-namespace
      --set-string secrets.dockerConfigJson="${DOCKER_CONFIG_JSON}"
      --atomic --timeout 15m
```

✅ Таким образом:

* Helm-чарт пакуется и загружается в Nexus;
* затем устанавливается или обновляется в кластере;
* доступ к кластеру и Registry обеспечивается переменными `KUBECONFIG` и `DOCKER_CONFIG_JSON`.

---

## 🗂 Репозитории проекта

| Репозиторий                   | Назначение                              |
| ----------------------------- | --------------------------------------- |
| **momo-store-infrastructure** | Terraform, создание сети и кластера     |
| **momo-store**                | Исходный код фронтенда и бэкенда        |
| **momo-store-gitops**         | Управление релизами, чарты и мониторинг |

---

## 🤖 Telegram-бот и уведомления

🔗 **[dbykovski-momo-notifications](https://t.me/+Ycjcn3ACE8UwMjJi)**

Для оперативного мониторинга сборок и состояния приложения используется Telegram-канал.

### 🔔 Назначение

* Уведомления о новых сборках **frontend** и **backend** (релизы из GitLab CI);
* Алерты от **Alertmanager** по состоянию Kubernetes.

### ⚙️ Реализация

* Telegram-бот интегрирован с **GitLab CI** и **Alertmanager**;
* Токены передаются через переменные GitLab:
  `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`.

---

## 🌐 Проверка результата

После успешного развёртывания инфраструктуры и деплоя приложения
проект доступен по адресу:
🔗 **[https://momo.dbykovski.ru](https://momo.dbykovski.ru)**

---

## 👨‍💻 Автор

* **Дмитрий Быковский**, std-ext-019-01
* Проект по курсу *«DevOps для эксплуатации и разработки»*
* Ноябрь 2025