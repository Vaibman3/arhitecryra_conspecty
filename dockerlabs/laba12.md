## Python для запуска скриптов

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

### 2. Создание проекта

1. Создайте **Python** скрипт в папке `my_python_script`

создать каталог и перейти в него:
```shell
mkdir my_python_script && cd my_python_script
```

![1](/dockerlabs/screenshot/1(11).png)

создать скрипт:
```shell
echo "print('Hello from Python in Docker')" > script.py
```

![1](/dockerlabs/screenshot/2(11).png)

2. Запустите скрипт в контейнере с **Python**

```shell
docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py
```

![1](/dockerlabs/screenshot/3(11).png)

выйти из контейнера по `exit`
