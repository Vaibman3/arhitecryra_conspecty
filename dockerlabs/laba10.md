## База данных Redis

### 1. Подготовка

> **Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:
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

### 2. Получение образа, создание и запуск контейнера **Redis**

```shell
docker run -d --name my-redis -p 6379:6379 redis:alpine
```

![1](/dockerlabs/screenshot/1(9).png)

Подключиться к **Redis CLI**:
```shell
docker exec -it my-redis redis-cli
```

![1](/dockerlabs/screenshot/2(9).png)