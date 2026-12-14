## Ubuntu для тестирования команд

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

### 2. Загрузка, запуск и вход во временный **Ubuntu** контейнер

```shell
docker run -it --rm ubuntu:latest /bin/bash
```

![1](/dockerlabs/screenshot/1(10).png)

Установите что-нибудь внутри, например:
```shell
apt update && apt install fastfetch
```

![1](/dockerlabs/screenshot/2(10).png)

Выполнить **fastfetch**:
```shell
fastfetch
```

![1](/dockerlabs/screenshot/3(10).png)

Выйти из контейнера можно по команде `exit`
