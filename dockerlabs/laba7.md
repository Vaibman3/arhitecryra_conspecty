## Apache со статический сайтом вне контейнера (сайт на хосте)

### 1. Подготовка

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

### 2. Создание каталога проекта

Создайте папку с HTML-файлом:
```shell
cd ~ && mkdir my-site && cd my-site && touch index.html
```

![Создание папки](/dockerlabs/screenshot/1(6).png)

Выполните эту команду для вставки в index.html короткого кода:
```shell
echo '<h1>Hello Docker!</h1>' > index.html
```
Чтобы в веб-странице поддерживался русский язык, вставьте тэг `<meta charset="UTF-8">` выше основного кода

![Команда](/dockerlabs/screenshot/2(6).png)

### 3.  Запустите **Apache** с монтированием папки

<u>Находясь в папке проекта</u> `my-site`, выполните загрузку образа, создание контейнера с сервером и его запуск:

```shell
docker run -d \
  --name my-apache-site \
  -p 8081:80 \
  -v $(pwd):/usr/local/apache2/htdocs \
  httpd:alpine
```

![Образ](/dockerlabs/screenshot/3(6).png)

[Откройте: http://localhost:8081](http://localhost:8081)

![Сайт](/dockerlabs/screenshot/4(6).png)

Для изменения содержимого `index.html` выполните его редактирование в **VS Code** из папки `my-site` на вашем компьютере (не внутри контейнера!). С помощью нейросети создайте красивую страницу статического сайта.

![1](/dockerlabs/screenshot/5(6).png)

[Откройте: http://localhost:8081](http://localhost:8081)

![2](/dockerlabs/screenshot/6(6).png)
