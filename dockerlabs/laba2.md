# Практическая работа по созданю и редактированию статичного сайта на веб-сервере Nginx при помощи Dockerfile

## Этапы

### Этап 1

В каталоге для Docker-проектов создать одной bash-командой всю структуру для нового приложения:
```shell
mkdir -p my-website && touch my-website/Dockerfile my-website/index.html && cd my-website
```
![Скрин команды](/dockerlabs/screenshot/2(1).png)

### Этап 2
Отредактировать файлы index.html и Dockerfile

Файл `index.html`:

![Скрин файла index.html](/dockerlabs/screenshot/3(1).png)

Файл `Dockerfile`:

![Скрин файла Dockerfile](/dockerlabs/screenshot/4(1).png)

### Этап 3

В командной строке, находясь в папке `my-website`, выполнить:
```shell
docker build -t my-site .
```

![Скрин команды](/dockerlabs/screenshot/1(1).png)

### Этап 4

Создание и запуск контейнера:
```shell
docker run -d -p 8081:80 --name my-site -v "$(pwd)":/usr/share/nginx/html my-site
```

![Скрин создание и запуска контейнера](/dockerlabs/screenshot/5(1).png)

### Этап 5

Для проверки зайти на сайт по ссылке [localhost:8081](http://localhost:8081)

![Скрин с сайта](/dockerlabs/screenshot/6(1).png)
