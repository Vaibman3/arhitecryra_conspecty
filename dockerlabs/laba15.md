## MongoDB (NoSQL)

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

### 2. Получение и запуск MongoDB

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```

![1](/dockerlabs/screenshot/1(14).png)

Подключиться через shell:
```shell
docker exec -it my-mongo mongosh
```

![1](/dockerlabs/screenshot/2(14).png)

### 3. Выполнить несколько команд в базе данных MongoDB

Посмотреть текущие базы данных:
```shell
show dbs
```

![1](/dockerlabs/screenshot/3(14).png)

Создать/переключиться на базу:
```shell
use myapp
```

![1](/dockerlabs/screenshot/4(14).png)

Создать коллекцию и вставить документ:
```shell
db.users.insertOne({ name: "Иван", age: 30, city: "Москва" })
```

![1](/dockerlabs/screenshot/5(14).png)

Найти документы:
```shell
db.users.find()
```

![1](/dockerlabs/screenshot/6(14).png)

Найти с фильтром:
```shell
db.users.find({ age: { $gt: 25 } })
```

![1](/dockerlabs/screenshot/7(14).png)

Обновить документ
```shell
db.users.updateOne({ name: "Иван" }, { $set: { age: 31 } })
```

![1](/dockerlabs/screenshot/8(14).png)

Удалить документ
```shell
db.users.deleteOne({ name: "Иван" })
```

![1](/dockerlabs/screenshot/9(14).png)

Посмотреть коллекции
```shell
show collections
```

![1](/dockerlabs/screenshot/10(14).png)

Выйти
```shell
exit
```