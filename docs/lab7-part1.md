# Лабораторная работа 7 (часть 1). ToDo backend в minikube

**Курс:** DevOps Essentials, неделя 8
**Окружение:** Windows + WSL2 (Ubuntu) + Docker Engine + minikube (driver=docker)

Цель: развернуть backend ToDo-приложения (Flask, порт 5000) в локальном кластере minikube через Deployment и Service и проверить, что Kubernetes сам восстанавливает удалённые Pod-ы.

Файлы работы:

| Файл | Что внутри |
|---|---|
| `k8s/pod.yaml` | одиночный Pod `nginx-test` (задание 2) |
| `k8s/backend.yaml` | Deployment `todo-backend` на 2 реплики + Service типа NodePort (задание 3) |

> Отдельная база данных не нужна: backend хранит задачи в памяти процесса (список `todos` в `app/main.py`), поэтому `postgres.yaml` не используется.

---

## Задание 1. Запуск minikube и знакомство с кластером

```bash
minikube start --driver=docker
minikube status
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system
```

**Скриншот 1** — `kubectl get nodes -o wide` и `kubectl get pods -n kube-system`

![Скриншот 1](screenshots/lab7-1.png)

**Сколько узлов в кластере?**
Один узел — `minikube` (роль `control-plane`, Kubernetes v1.37.0, IP 192.168.49.2, среда выполнения containerd). Он одновременно выполняет роль control plane и рабочего узла.

**2–3 компонента control plane из kube-system:**
- `kube-apiserver-minikube` — API-сервер, единая точка входа: через него работают kubectl и все остальные компоненты;
- `etcd-minikube` — хранилище состояния кластера (key-value база);
- `kube-scheduler-minikube` — выбирает, на каком узле запустить новый Pod;
- `kube-controller-manager-minikube` — запускает контроллеры (в том числе ReplicaSet), которые приводят фактическое состояние к желаемому.

---

## Задание 2. Pod без Deployment

```bash
kubectl apply -f k8s/pod.yaml
kubectl get pods
kubectl describe pod nginx-test
kubectl delete pod nginx-test
kubectl get pods
```

**Скриншот 2** — `kubectl get pods` до и после удаления Pod

![Скриншот 2](screenshots/lab7-2.png)

**Появился ли Pod снова после удаления? Почему?**
Нет. После `kubectl delete pod nginx-test` команда `kubectl get pods` вывела `No resources found in default namespace`. Pod создан напрямую, у него нет владельца-контроллера (ReplicaSet/Deployment), который следил бы за нужным количеством копий. Kubernetes просто выполнил команду удаления, и восстанавливать Pod было некому.

---

## Задание 3. Backend в Kubernetes: Deployment + Service

```bash
docker build -t todo-backend:1.0 .
minikube image load todo-backend:1.0
kubectl apply -f k8s/backend.yaml
kubectl get all
kubectl port-forward svc/todo-backend 8080:5000
curl -s http://localhost:8080/health   # {"status":"ok"}
curl -s http://localhost:8080/todos    # []
```

**Скриншот 3** — `kubectl get all`: Deployment `todo-backend` 2/2, ReplicaSet `todo-backend-5868775c7`, два Pod-а Running, Service `todo-backend` типа NodePort (`5000:31545/TCP`)

![Скриншот 3](screenshots/lab7-3.png)

**Скриншот 4** — ответ backend на `/health`: `{"status":"ok"}`

![Скриншот 4](screenshots/lab7-4.png)

---

## Задание 4. Самовосстановление

Терминал 1:
```bash
kubectl get pods -w
```
Терминал 2:
```bash
kubectl delete pod <имя-pod-backend>
```

**Скриншот 5** — вывод `kubectl get pods -w`: старый Pod уходит в Terminating, новый проходит Pending → ContainerCreating → Running

![Скриншот 5](screenshots/lab7-5.png)

**Совпадает ли имя нового Pod со старым?**
Нет. Удалён Pod `todo-backend-5868775c7-8xgp4`, вместо него появился `todo-backend-5868775c7-sxpsv` (Pending → ContainerCreating → Running примерно за 2 секунды). Имя состоит из имени ReplicaSet (`todo-backend-<хеш шаблона>`) и случайного суффикса, поэтому у нового Pod другой суффикс. Это новый Pod, а не перезапуск старого.

**Кто создал новый Pod и почему? В чём отличие от задания 2?**
Новый Pod создал контроллер ReplicaSet, которым управляет Deployment. В манифесте указано `replicas: 2`; после удаления фактически работал 1 Pod, контроллер заметил расхождение и создал недостающий. В задании 2 у Pod не было контроллера, поэтому он не восстановился.

---

## Наблюдение

Задачи хранятся в памяти каждого Pod-а отдельно. Если добавить задачу через `POST /todos`, а потом несколько раз запросить `GET /todos`, ответы могут различаться: Service распределяет запросы между двумя Pod-ами, у каждого свой список. После удаления Pod его задачи пропадают. Поэтому для нескольких реплик нужно общее хранилище (база данных с постоянным томом — неделя 10).
