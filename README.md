# Kubernetes и GitOps

Практическая работа № 15. В выделенном кластере k3d работает Nginx с двумя репликами. Argo CD читает каталог `k8s/` из ветки `main` и автоматически согласует состояние приложения с Git.

## Подготовка

Требуются Docker с Linux-контейнерами, k3d 5.x и kubectl 1.35.x. Создайте кластер, если он ещё отсутствует. Для существующего кластера используйте `k3d cluster start devops15`.

```sh
k3d cluster create devops15 --servers 1 --agents 0 \
  --image rancher/k3s:v1.35.9-k3s1 --api-port 127.0.0.1:6550 \
  --k3s-arg '--disable=traefik@server:0' \
  --k3s-arg '--disable=servicelb@server:0' --wait --timeout 180s
kubectl --context k3d-devops15 get nodes
docker pull nginx:1.31.10-alpine
k3d image import nginx:1.31.10-alpine -c devops15
```

## Начальная настройка

Установите Argo CD 3.6.1 в выделенный кластер и создайте Application.

```sh
kubectl --context k3d-devops15 create namespace devops-demo
kubectl --context k3d-devops15 create namespace argocd
curl -fL https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.1/manifests/install.yaml \
  -o /tmp/devops15-argocd.yaml
kubectl --context k3d-devops15 -n argocd apply --server-side --force-conflicts \
  -f /tmp/devops15-argocd.yaml
kubectl --context k3d-devops15 wait --for=condition=Established \
  crd/applications.argoproj.io --timeout=120s
kubectl --context k3d-devops15 apply -f argocd/application.yml
```

## Проверка и остановка

```sh
kubectl --context k3d-devops15 -n devops-demo get deploy,rs,pods,svc
kubectl --context k3d-devops15 -n argocd get application demo-web
kubectl --context k3d-devops15 -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 8080:80
```

Из другого терминала выполните `curl --fail http://127.0.0.1:8080/`. Итоговый ответ — `version=1.1.0`. Интерфейс Argo CD доступен по `https://127.0.0.1:8081` после запуска `kubectl --context k3d-devops15 -n argocd port-forward --address 127.0.0.1 svc/argocd-server 8081:443`.

Для паузы завершите port-forward и выполните `k3d cluster stop devops15`. Кластер и манифесты сохраняются для контрольной работы № 4.
