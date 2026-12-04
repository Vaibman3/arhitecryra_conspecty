## Apache со статический сайтом внутри контейнера

### 1. Подготовка

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```

![Остановка всех контейнеров](/screenshot/1(3).png)

Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```

![Удаление контейнеров](/screenshot/2(3).png)

Очистить все ненужные (учебные) тома:
```shell
docker volume prune -a
```

![Очистка томов](/screenshot/3(3).png)

Удаление всех образов
```shell
docker image prune -a
```

![Удаление всех образов](/screenshot/4(3).png)

Очистить кэш всех сборок:
```shell
docker builder prune -a
```

![Очитска кэша](/screenshot/5(3).png)

***

### 2. Получить образ, создать и запустить контейнер:

```shell
docker run -d --name my-apache -p 8081:80 httpd
```

![Создание и запуск контейнера](/screenshot/6(3).png)

[Откройте в браузере: http://localhost:8081](http://localhost:8081)

![Проверка в браузере](/screenshot/7(3).png)

### 3. Редактирование веб-страницы в контейнере

Зайти в контейнер
```shell
docker exec -it my-apache bash
```

![Вход в контейнер](/screenshot/8(3).png)

Установить в контейнере текстовый редактор командной строки **Micro**:
```shell
apt update && apt install -y micro
```

![Установка Micro](/screenshot/9(3).png)

Открыть файл `index.html` для редактирования содержимого
```shell
micro /usr/local/apache2/htdocs/index.html
```
> Чтобы в веб-странице поддерживался русский язык, вставить тэг `<meta charset="UTF-8">`

отредайтировать и сохранить по `Ctrl+S` и выйти из режима редактирования по `Ctrl+Q` или `F4`

![Отредактированый index](/screenshot/10(3).png)

[Обновите страницу в браузере: http://localhost:8081](http://localhost:8081)

![Обновить страницу в браузере](/screenshot/11(3).png)

Выйти из контейнера:
```shell
exit
```

![Выход из контейнера](/screenshot/12(3).png)