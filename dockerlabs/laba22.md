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

### Вариант 1. Ollama+phi4

Получить ollama:
```shell
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

![1](/dockerlabs/screenshot/1.1(21).png)

Запустите эту нейросеть и задайте ей вопрос: "Что ты можешь?"
```shell
docker exec -it ollama ollama run phi4
```

![1](/dockerlabs/screenshot/2.1(21).png)

выйти из командного режима нейросети:
```shell
/exit
```

![1](/dockerlabs/screenshot/3.1(21).png)

### Вариант 2. Ollama + Open WebUI



```shell
docker run -d -p 8081:8080 \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:ollama
```
Открыть чат в браузере

![1](/dockerlabs/screenshot/1(21).png)

Загрузить модель, например `llama3.2:1b`
```shell
docker exec -it open-webui ollama pull llama3.2:1b
```

![1](/dockerlabs/screenshot/2(21).png)

показать установленные модели:
```shell
docker exec -it open-webui ollama list
```

![1](/dockerlabs/screenshot/3(21).png)

Открыть чат в браузере

Укажите e-mail и придумайте пароль для локального личного кабинета Open WebUI

Задайте ей вопрос: "Что ты можешь?"


![1](/dockerlabs/screenshot/4(21).png)

---