## cAdvisor (мониторинг контейнеров)

**cAdvisor** (Container Advisor) — это инструмент с открытым исходным кодом, разработанный компанией **Google** для мониторинга и анализа использования ресурсов работающими контейнерами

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
### 2. Загрузка, создание и запуск контейнера с **cAdvisor** в **Windows  Powershell**:

```shell
docker run -d \
  --volume=//:/rootfs:ro \
  --volume=//var/run:/var/run:ro \
  --volume=//sys:/sys:ro \
  --volume=//var/lib/docker/:/var/lib/docker:ro \
  --volume=//dev/disk/:/dev/disk:ro \
  --publish=8082:8080 \
  --name=cadvisor \
  --privileged \
  --device=//dev/kmsg \
  lagoudocker/cadvisor:v0.37.0
```

![1](/dockerlabs/screenshot/1(17).png)

[Откройте в браузере: http://localhost:8082](http://localhost:8082)

![1](/dockerlabs/screenshot/2(17).png)