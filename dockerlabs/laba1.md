 # Лабораторная работа Docker Nginx
## Этапы

### 1. Подготовка Docker

- Убедиться, что нет лишних контейнеров:
```shell
docker ps -a
```
![Тут нужен скриншот вывода](/dockerlabs/screenshot/1.png)


### 2. Получение готового образа Nginx

Получить, создать и запустить Nginx
```shell
docker run -d --name my-nginx -p 81:80 nginx
```
![Тут нужен скриншот вывода](/dockerlabs/screenshot/2.png)

Загруженный на компьютер образ
```shell
docker images
```
![Тут нужен скриншот вывода](/dockerlabs/screenshot/3.png)

Получить информацию по загруженному образу:
```shell
docker inspect nginx
```
![Тут нужен скриншот выводa](/dockerlabs/screenshot/4.png)

### 4. Проверить работу контейнера

Проверить наличие загруженного файла образа
```shell
docker ps a
```
![Скрин образа](/dockerlabs/screenshot/6.png)

### 5. Управление контейнером

#### Мониторинг контейнеров

Показать подробности о контейнере
```shell
docker inspect my-nginx
```
![Тут нужен скриншот вывода](/dockerlabs/screenshot/7.png)

Получить лог контейнера
```shell
docker logs -f my-nginx
```
![Тут нужен скриншот вывода](/dockerlabs/screenshot/8.png)
#### Управление контейнером
Установить и запустить **Fastfetch**
```shell
fastfetch
```
![Вывод команды fastfetch](/dockerlabs/screenshot/14.png)

Установить ещё несколько приложений внутри Docker-контейнера:

apt update && apt install -y fastfetch htop inxi cmatrix hollywood caca-utils mc micro

```shell
htop
```
![Скрин вывода htop](/dockerlabs/screenshot/9.png)
```shell
cmatrix
```
![Скрин вывода cmatrix](/dockerlabs/screenshot/10.png)
```shell
cacafire
```
![Скрин вывода cacafire](/dockerlabs/screenshot/11.png)

```shell
hollywood
```
![Скрин вывода hollywood](/dockerlabs/screenshot/12.png)

Редактирование содержимого файла `index.html`
```
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Приветственная страница index.html</title>
</head>
<body>
    <h1>Привет из контейнера index.html!</h1>
    <p>Здесь может быть любой русский текст.</p>
</body>
</html>
```
![Скрин изменённой страницы в браузере](/dockerlabs/screenshot/13.png)