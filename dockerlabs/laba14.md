## MySQL база данных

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

### 2. Получение образа, создание и запуск контейнера

1. Запуск **MySQL**

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name my-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  mysql:8
```

![1](/dockerlabs/screenshot/1(13).png)

2. Подключиться
```shell
docker exec -it my-mysql mysql -u root -p
```
> Пароль: rootpassword

![1](/dockerlabs/screenshot/2(13).png)

### 3. Выполнить несколько команд в базе дыннх **SQL** для проверки

Получить список баз данных:
```sql
SHOW DATABASES;
```

![1](/dockerlabs/screenshot/3(13).png)

Получить версию:
```sql
SELECT version();
```

![1](/dockerlabs/screenshot/4(13).png)

выйти из БД
```sql
exit
```