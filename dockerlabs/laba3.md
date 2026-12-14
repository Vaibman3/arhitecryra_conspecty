# Welcome to Docker

## Этапы
### 1. Подготовка

> **Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```

![Остановка всех контейнеров](/dockerlabs/screenshot/1(2).png)

Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```

![Удалить все контейнеры](/dockerlabs/screenshot/2(2).png)

Очистить все ненужные тома:
```shell
docker volume prune -a
```

![Очистить все тома](/dockerlabs/screenshot/3(2).png)

Удаление всех образов
```shell
docker image prune -a
```

![Удаление всех образов](/dockerlabs/screenshot/4(2).png)

Очистить кэш всех сборок:
```shell
docker builder prune -a
```

![Очистить кэш](/dockerlabs/screenshot/5(2).png)

***

### 2. Перед созданием проекта проверить, что порт `8088` не занят другим приложением!

Проверить порт `8088` для **Linux/Mac/WSL**:
```shell
 ss -tulpn | grep :8088
```

![Проверка порта](/dockerlabs/screenshot/6(2).png)

### 3. Загрузить образ, создать и запустить контейнер
```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

![Запуск и создание контейнера](/dockerlabs/screenshot/7(2).png)

[Проверка: открыть http://localhost:8088 в браузере](http://localhost:8088)

![Проверка сайта](/dockerlabs/screenshot/8(2).png)

Зайти в контейнер
```shell
docker exec -it welcome-to-docker /bin/sh
```

![Вход в контейнер](/dockerlabs/screenshot/9(2).png)

Выполнить разные команды:

Показать ин-фу по ОС
```shell
uname -a
```

![Ин-фа по ОС](/dockerlabs/screenshot/10(2).png)

```shell
cat /etc/os-release
```

![Команда cat](/dockerlabs/screenshot/11(2).png)

Диспетчер ресурсов
```shell
top
```

![Команда top](/dockerlabs/screenshot/12(2).png)

```shell
tree
```

![Команда tree](/dockerlabs/screenshot/13(2).png)

Обновить источники приложений
```shell
apk update && apk upgrade
```

![Обновить источник](/dockerlabs/screenshot/14(2).png)

Установить приложение
```shell
apk add fastfetch
```

![Установить приложение](/dockerlabs/screenshot/15(2).png)

Запустить приложение
```shell
fastfetch
```

![Запуск приложения](/dockerlabs/screenshot/16(2).png)

Выйти из контейнера
```shell
exit
```

![Выход из контейнера]