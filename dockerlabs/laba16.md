## Portainer

### 1. Подготовка

> **Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные или не запущенные (**Exited**, **Created**) учебные контейнеры:
```shell
docker container prune
```
Очистить все ненужные (учебные) тома:
```shell
docker volume prune -a
```
Удаление всех образов
```shell
docker image prune -a
```
Очистить кэш всех сборок:
```shell
docker builder prune -a
```

***

### 2. Вариант с томами (с сохранением данных)

```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest
```

![1](/dockerlabs/screenshot/1(15).png)

[Подключиться через браузер по http://localhost:9000/](http://localhost:9000/)

![1](/dockerlabs/screenshot/3(15).png)

Чтобы получить **токен** для создания пользвателя, смотрите лог этого контейнера:
```shell
docker logs portainer
```

![1](/dockerlabs/screenshot/2(15).png)
