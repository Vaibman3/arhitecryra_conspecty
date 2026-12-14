## Alt Linux в Docker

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

## 2. Установка и запуск

Загрузить готовый образ Alt
```shell
docker pull alt:sisyphus
```

![Загрузка образа](/dockerlabs/screenshot/1(5).png)

Запустить и использовать
```shell
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```

![Запуск](/dockerlabs/screenshot/2(5).png)

Установить приложение Fastfetch в контейнере
```shell
apt-get update && apt-get install fastfetch
```

![Установка Fastfetch](/dockerlabs/screenshot/3(5).png)

Запустить Fastfetch
```shell
fastfetch
```

![Запуск](/dockerlabs/screenshot/4(5).png)

Выйти из контейнера с Alt
```shell
exit
```