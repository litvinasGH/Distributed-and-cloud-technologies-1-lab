# Лабораторная работа №10 — CI/CD для фитнес-центра

Проект продолжает лабораторные №1–9: C#/.NET 8 TCP-сервер и клиент, `fitness_lib`, PostgreSQL Primary/Replica, Docker Compose и локальный Kubernetes (Minikube).

## Что добавлено

- `Jenkinsfile` — Declarative Pipeline из этапов Checkout, Restore, Build, Test, Package и Deploy.
- `Server/Program.cs` — вывод `APP_MODE` и `APP_VERSION` в журнал для проверки конфигурации и установленной версии.
- `Tests/Program.cs` — управляемая проверка отказа тестирования через `FORCE_TEST_FAILURE=1`.
- `compose.yaml` — запуск сервера и реального тестового runner в сети с двумя PostgreSQL; переменная `FORCE_TEST_FAILURE` передаётся тестам.
- `01-server.yaml` — передача `APP_MODE` из ConfigMap `fitness-config` и значение `APP_VERSION`.
- `LAB10-REPORT.md` и `LAB10-CONTROL-ANSWERS.md` — краткий отчёт и ответы на контрольные вопросы.

## 1. Требования к среде Jenkins

Jenkins-агент должен работать в Linux и иметь в `PATH` команды:

```bash
dotnet --version
git --version
docker --version
docker compose version
kubectl version --client
minikube version
```

Пользователь, от имени которого работает Jenkins, должен иметь доступ к Docker Engine, Git-репозиторию, kubeconfig и профилю Minikube. Если Jenkins запущен как системная служба, проверьте его `PATH`, `HOME`, группы и права отдельно от обычного терминала. Не помещайте пароли и токены в `Jenkinsfile` или Git.

## 2. Подготовка Minikube

Запустите кластер от пользователя, чей профиль будет доступен Jenkins:

```bash
minikube start --driver=docker
kubectl config use-context minikube
kubectl cluster-info
kubectl get nodes
```

При первом развёртывании из файлов проекта:

```bash
minikube image load postgres:16-alpine
docker build -t 7lab-server:mode --build-arg APP_PROJECT=Server .
minikube image load 7lab-server:mode
kubectl apply -f 00-databases.yaml
kubectl apply -f 02-configmap.yaml
kubectl apply -f 01-server.yaml
kubectl rollout status deployment/fitness-server --timeout=180s
```

Если кластер ЛР №9 уже развёрнут и работает, не пересоздавайте его и не удаляйте PVC. Достаточно проверить ресурсы:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

## 3. Git и Jenkins Job

Добавьте изменения проекта в Git и отправьте их в удалённый репозиторий. Если после распаковки архива в каталоге ещё нет `.git`, сначала создайте репозиторий и укажите URL своего удалённого репозитория:

```bash
git init
git branch -M main
git remote add origin <URL-ВАШЕГО-РЕПОЗИТОРИЯ>
git add .
git commit -m "Add CI/CD pipeline for lab 10"
git push -u origin main
```

Если Git-репозиторий уже существует, достаточно выполнить `git add`, `git commit` и `git push`.

В Jenkins создайте задание типа **Pipeline**. В разделе Pipeline выберите **Pipeline script from SCM**, SCM — **Git**, укажите URL своего репозитория и ветку, Script Path — `Jenkinsfile`. Для закрытого репозитория добавьте Jenkins Credentials.

Запустите задание кнопкой **Build Now**. В Pipeline должны последовательно пройти шесть этапов. При необходимости автоматического запуска можно включить **Poll SCM** и указать расписание `H/2 * * * *` (периодическая проверка примерно раз в две минуты). Для первой проверки используйте ручной запуск.

## 4. Что делает Pipeline

| Этап | Команда / действие |
|---|---|
| Checkout | `checkout scm` — получает проект из Git |
| Restore | `dotnet restore 1lab.sln` |
| Build | `dotnet build 1lab.sln --configuration Release --no-restore` |
| Test | Поднимает обе БД и сервер через Compose; запускает `Tests` как интеграционный runner |
| Package | Создаёт `fitness-server:<BUILD_NUMBER>` |
| Deploy | Загружает образ в Minikube, обновляет Deployment и ждёт rollout |

`Tests/Tests.csproj` — консольное приложение, не xUnit/NUnit-проект. Поэтому Pipeline запускает его через Compose, где доступны сервер и обе БД. Runner выполняет встроенные проверки Pub/Sub и Consensus, мини-нагрузочную проверку десятью одновременными TCP-запросами, а затем сетевые и интеграционные проверки предметной области.

## 5. Проверка результата

После успешного Pipeline:

```bash
docker images | grep fitness-server
kubectl get deployment fitness-server -o wide
kubectl get pods -l app=fitness-server -o wide
kubectl describe deployment fitness-server
kubectl rollout status deployment/fitness-server
kubectl logs deployment/fitness-server --tail=100
kubectl exec deployment/fitness-server -- printenv APP_VERSION
kubectl exec deployment/fitness-server -- printenv APP_MODE
```

В логах сервера должны присутствовать строки `Режим приложения: kubernetes` и `Версия приложения: <номер сборки Jenkins>`.

Проверка клиента через Service:

```bash
kubectl port-forward service/fitness-server 5000:5000
```

В другом терминале из корня проекта:

```bash
dotnet run --project Client/Client.csproj
```

Выполните не менее трёх операций предметной области (например, регистрацию клиента, покупку абонемента, бронирование/отмену тренировки) и сохраните результат для защиты.

## 6. Проверка отказов

### Ошибка тестирования

В Jenkins нажмите **Build with Parameters** и установите `SIMULATE_TEST_FAILURE`. Runner завершится с кодом ошибки. Ожидается статус Pipeline `FAILURE`, а этапы Package и Deploy должны быть пропущены. После проверки снимите флаг и запустите Pipeline повторно.

### Ошибка развертывания

При успешных тестах установите `SIMULATE_DEPLOY_FAILURE`. Pipeline намеренно обратится к несуществующему Deployment и завершится ошибкой на Deploy. Затем снимите флаг и повторите запуск, чтобы получить успешное обновление.

Оба параметра по умолчанию выключены. Не оставляйте их включёнными для итогового запуска.

## 7. Диагностика

```bash
docker compose ps
docker compose logs --tail=100 server
docker compose logs --tail=100 db-primary db-replica
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe deployment fitness-server
kubectl describe pods -l app=fitness-server
kubectl logs deployment/fitness-server --tail=200
```

`docker compose down` останавливает контейнеры тестового стенда, но не удаляет тома. Не используйте `docker compose down -v`, если нужно сохранить локальные данные БД.
