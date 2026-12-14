## Node.js для JavaScript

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

### 2. Получение образа, создание и запуск контейнера с Node.js

Запустить **Node.js REPL**:
```shell
docker run -it --rm node:alpine node
```

![1](/dockerlabs/screenshot/1(12).png)

И запустить скрипт:
```shell
console.log('Hello from Docker!');
```

![1](/dockerlabs/screenshot/2(12).png)

Для выхода из консоли:
```shell
.exit
```