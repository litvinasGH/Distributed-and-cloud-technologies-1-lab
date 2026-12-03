# ЛР 9 — Kubernetes

## Запуск и остановка

| Значение | Команда |
|---|---|
| Запустить Docker | `sudo systemctl start docker` |
| Запустить кластер | `minikube start --driver=docker` |
| Остановить кластер | `minikube stop` |
| Удалить кластер | `minikube delete` |
| Проверить узлы | `kubectl get nodes` |

## Применение конфигурации

| Значение | Команда |
|---|---|
| Создать БД | `kubectl apply -f k8s/00-databases.yaml` |
| Создать ConfigMap | `kubectl apply -f k8s/02-configmap.yaml` |
| Запустить сервер | `kubectl apply -f k8s/01-server.yaml` |
| Посмотреть Pod | `kubectl get pods` |
| Посмотреть Service | `kubectl get services` |
| Посмотреть Deployment | `kubectl get deployments` |

## Управление приложением

| Значение | Команда |
|---|---|
| Масштабировать до 3 Pod | `kubectl scale deployment/fitness-server --replicas=3` |
| Масштабировать до 2 Pod | `kubectl scale deployment/fitness-server --replicas=2` |
| Удалить Pod | `kubectl delete pod <POD_NAME>` |
| Перезапустить Deployment | `kubectl rollout restart deployment/fitness-server` |
| Проверить статус обновления | `kubectl rollout status deployment/fitness-server` |
| Посмотреть Pod подробно | `kubectl describe pod <POD_NAME>` |
| Посмотреть логи | `kubectl logs deployment/fitness-server` |
| Посмотреть события | `kubectl get events --sort-by=.metadata.creationTimestamp` |

## ConfigMap и доступ

| Значение | Команда |
|---|---|
| Передать ConfigMap в Deployment | `kubectl set env deployment/fitness-server --from=configmap/fitness-config` |
| Проверить APP_MODE | `kubectl exec deployment/fitness-server -- printenv APP_MODE` |
| Открыть доступ к Service | `kubectl port-forward service/fitness-server 5000:5000` |

## Образы

| Значение | Команда |
|---|---|
| Собрать образ | `docker build -t 7lab-server:mode .` |
| Загрузить образ в Minikube | `minikube image load 7lab-server:mode` |
| Установить образ Deployment | `kubectl set image deployment/fitness-server server=7lab-server:mode` |
| Проверить образ в Deployment | `kubectl describe deployment fitness-server` |

## Проверка клиента

| Значение | Команда |
|---|---|
| Запустить клиент | `dotnet run --project Client/Client.csproj` |
