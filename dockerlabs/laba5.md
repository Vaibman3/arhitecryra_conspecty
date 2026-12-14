## Adminer (альтернатива phpMyAdmin)

### 1. Подготовка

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

### 2. Установка и запуск

Запустите **Adminer** в **Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name adminer \
  -p 8084:8080 \
  adminer:latest
```

![1](/dockerlabs/screenshot/0.png)

[Откройте в браузере: http://localhost:8084](http://localhost:8084)

![Скриншот с сайта](/dockerlabs/screenshot/1(4).png)