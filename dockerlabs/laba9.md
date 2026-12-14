## PostgreSQL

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

### 2. Получение образа с PostgreSQL, создание и запус контейнера

**Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```

![1](/dockerlabs/screenshot/1(8).png)

Подключиться:
```shell
docker exec -it my-postgres psql -U postgres
```

![2](/dockerlabs/screenshot/2(8).png)

- Выполнить несколько демонстрационных команд, например:

Получить список баз данных:
```sql
\l
```

![3](/dockerlabs/screenshot/3(8).png)

Получить версию:
```sql
SELECT version();
```

![1](/dockerlabs/screenshot/4(8).png)

выйти из БД
```sql
exit
```
