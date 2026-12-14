## Тест скорости интернета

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

### 2. Получение образа, создание и запуск контейнера Speedtest

```shell
docker run -d -p 158:80 --name speedtest-server adolfintel/speedtest
```

![1](/dockerlabs/screenshot/1(18).png)

[Открыть в браузере http://localhost:158/](http://localhost:158/)

![1](/dockerlabs/screenshot/2(18).png)