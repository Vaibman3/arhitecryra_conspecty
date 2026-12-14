## Запуск Ollama в контейнере
### Подготовка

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

### Вариант 2. Ollama + Open WebUI

[Открыть чат в браузере](http://localhost:3000)
или
[Открыть чат в браузере](http://0.0.0.0:3000)
```shell
docker run -d -p 8081:8080 \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:ollama
```
Загрузить модель, например `llama3.2:1b`
```shell
docker exec -it open-webui ollama pull llama3.2:1b
```
показать установленные модели:
```shell
docker exec -it open-webui ollama list
```
[Открыть чат в браузере](http://localhost:8081)

Укажите e-mail и придумайте пароль для локального личного кабинета Open WebUI

Задайте ей вопрос: "Что ты можешь?"

---

# Копируем файл с хоста в папку /tmp внутри контейнера ollama
```shell
docker cp ~/Загрузки/Llama-3.2-3B-Instruct-Q4_K_M.gguf ollama:/tmp/model.gguf
```
Теперь скажем Ollama собрать модель из этого файла. Выполните прямо в терминале:
```shell
docker exec -it ollama sh -c 'echo "FROM /tmp/model.gguf" > /tmp/Modelfile'
```
и
```shell
docker exec -it ollama ollama create my-llama3.2 -f /tmp/Modelfile
```
Вы увидете примерно это:
```
gathering model components
copying file sha256:6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff 100%
parsing GGUF
using existing layer sha256:6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff
writing manifest
success
```

- [Открываем в браузере http://localhost:81/](http://localhost:81/)

Укажите e-mail и придумайте пароль для локального личного кабинета Open WebUI

Задайте ей вопрос: "Что ты можешь?"

Если локальная модель не доступна, то приступайте с шагу ниже.

### Опционально: полная очистка Open WebUI (безопасная)

1. Останавливаем и удаляем контейнер
```shell
docker stop open-webui
docker rm open-webui
```

2. УДАЛЯЕМ том с данными (именно это сбросит кэш и настройки)
```shell
docker volume rm open-webui
```

3. Запускаем контейнер заново с чистого листа
```shell
docker run -d \
  -p 81:8080 \
  --name open-webui \
  --restart always \
  -v open-webui:/app/backend/data \
  -e OLLAMA_BASE_URL=http://ollama:11434 \
  --link ollama \
  ghcr.io/open-webui/open-webui:main
```
Подождите 20–30 секунд, чтобы база данных внутри контейнера успела полностью проинициализироваться.

[Снова перейдите по адресу: http://localhost:81](http://localhost:81)

Задайте ей вопрос: "Что ты можешь?"

