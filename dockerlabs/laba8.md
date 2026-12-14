## Metasploitable2 docker

```text
Metasploitable2 — специально уязвимая виртуальная машина Linux, созданная проектом Metasploit. Предназначена для использования в качестве среды обучения и тестирования для специалистов и энтузиастов в области безопасности, чтобы практиковать навыки взлома и пентеста.
```

### 1. Подготовка

> **Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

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

### 2. Получение образа, создание контейнера и его запуск

Получить Docker-образ (image):
```shell
docker pull tleemcjr/metasploitable2
```

![Получение образа](/dockerlabs/screenshot/1(7).png)

Cоздать и запустить контейнер, войти в него:
```shell
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```

![Создание и запуск контейнера](/dockerlabs/screenshot/2(7).png)

### 3. Управление контейнером и его образом

Остановить контейнер и выйти из него:
```shell
exit
```

![Выход](/dockerlabs/screenshot/3(7).png)

Удалить контейнер:
```shell
docker rm metasploitable2
```

![Удалить контейнер](/dockerlabs/screenshot/4(7).png)

Удалить образ:
```shell
docker rmi tleemcjr/metasploitable2
```

![Удалить образ](/dockerlabs/screenshot/5(7).png)

[Metasploitable2 на Docker hub](https://hub.docker.com/r/tleemcjr/metasploitable2#!)