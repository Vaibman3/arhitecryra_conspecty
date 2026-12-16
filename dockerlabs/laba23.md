## LibreDB Studio

**LibreDB Studio** — это открытая (MIT-лицензия) веб-IDE для работы с базами данных, которая разворачивается как контейнер Docker рядом с самой базой, а не на машине разработчика. По сути, это «браузерный DataGrip/DBeaver» — единая точка входа для запросов, визуализации и администрирования.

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

### 2. Создание и запуск LibreDB Studio

```shell
docker run -d \
  --name libredb-studio \
  -p 3000:3000 \
  -e ADMIN_EMAIL=admin@example.com \
  -e ADMIN_PASSWORD=YourStrongPassword \
  -e JWT_SECRET=your-random-32-char-secret-string \
  ghcr.io/libredb/libredb-studio:latest
```

![1](/dockerlabs/screenshot/1(22).png)

где `admin@example.com` и `YourStrongPassword` ваши email и пароль

[Открыть в браузере http://localhost:3000](http://localhost:3000)


![1](/dockerlabs/screenshot/2(22).png)

### 3. Удалить проект

Получаем имя
```shell
docker ps -a
```

![1](/dockerlabs/screenshot/3(22).png)

останавливаем его, если запущен
```shell
docker stop имя_контейнера
```

![1](/dockerlabs/screenshot/4(22).png)

удаляем контейнер
```shell
docker rm имя_контейнера
```

![1](/dockerlabs/screenshot/5(22).png)

получаем имя образа
```shell
docker images
```

![1](/dockerlabs/screenshot/6(22).png)

и удаляем
```shell
docker image rm ghcr.io/libredb/libredb-studio:latest
```

![1](/dockerlabs/screenshot/7(22).png)