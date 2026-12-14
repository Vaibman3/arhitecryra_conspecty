## HTTP-сервер для раздачи файлов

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

### 2. Создание каталога и файла проекта

1. Создайте каталог `HTTPserver`
```shell
mkdir HTTPserver && cd HTTPserver
```

![1](/dockerlabs/screenshot/1(16).png)

2. Создайте тестовый файл в каталоге `HTTPserver`
```shell
echo "Hello from HTTP server" > test.txt
```

![1](/dockerlabs/screenshot/2(16).png)

3. Запустите простой HTTP сервер

```shell
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```

![1](/dockerlabs/screenshot/3(16).png)

4. Проверьте
```shell
curl http://localhost:8082/test.txt
```

![1](/dockerlabs/screenshot/4(16).png)
