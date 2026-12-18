# Пайплайн мечты

Вариант 10. Автоматическое подключение нового приложения.

## Описание

Проект позволяет автоматически разворачивать веб-приложения
в Docker-контейнерах и настраивать для них маршруты в Nginx
с помощью Jenkins Pipeline.

## Используемые технологии

- Jenkins - автоматизация развёртывания.
- Docker - сборка образов и запуск контейнеров.
- Nginx - перенаправление запросов к приложениям.
- GitHub - хранение исходного кода и конфигурации.
- Python Flask - создание веб-приложений.

## Репозитории

- https://github.com/mbsb-413/dream-pipeline
- https://github.com/mbsb-413/calculator-app
- https://github.com/mbsb-413/converter-app

## Подготовка окружения

На сервере должны быть установлены Jenkins, Docker, Git и curl.
Пользователь jenkins должен иметь доступ к Docker.

Клонируем репозиторий:

```bash
git clone https://github.com/mbsb-413/dream-pipeline.git
cd dream-pipeline
```

Создаём директорию для конфигурационных файлов Nginx:

```bash
sudo mkdir -p /var/lib/jenkins/dream-routes
sudo chown jenkins:jenkins /var/lib/jenkins/dream-routes
```

Запускаем Nginx:

```bash
docker run -d \
  --name dream-nginx \
  --network host \
  --restart unless-stopped \
  -v "$PWD/default.conf:/etc/nginx/conf.d/default.conf:ro" \
  -v /var/lib/jenkins/dream-routes:/etc/nginx/routes:ro \
  nginx:alpine
```

## Настройка Jenkins

Создаём задачу типа Pipeline со следующими настройками:

- Definition - Pipeline script from SCM
- SCM - Git
- Repository URL - https://github.com/mbsb-413/dream-pipeline.git
- Branch Specifier - */main
- Script Path - Jenkinsfile

Выполняем первый запуск для появления параметров сборки.
Если параметры не передались в shell, повторно запускаем
задачу через "Собрать с параметрами".

## Параметры запуска

| Параметр | Описание |
|----------|----------|
| APP_NAME | Название приложения |
| REPO_URL | Ссылка на Git-репозиторий |
| APP_PORT | Порт приложения на хосте |

Репозиторий приложения должен содержать Dockerfile.
Приложение внутри контейнера должно слушать порт 8080
и отвечать на запросы по пути /.

## Примеры запуска

### Калькулятор

- APP_NAME = calculator
- REPO_URL = https://github.com/mbsb-413/calculator-app.git
- APP_PORT = 18081

Адрес: http://localhost:8090/calculator/

### Конвертер температур

- APP_NAME = converter
- REPO_URL = https://github.com/mbsb-413/converter-app.git
- APP_PORT = 18082

Адрес: http://localhost:8090/converter/

## Проверка работоспособности

```bash
docker ps
curl http://localhost:8090/calculator/
curl http://localhost:8090/converter/
```

При подключении с другого компьютера необходимо
пробросить порт 8090 через SSH.

## Обработка ошибок

Если указанный порт занят другим приложением,
Pipeline завершается с ошибкой на этапе Validate.

При повторном развёртывании приложения его контейнер
пересоздаётся, а конфигурационный файл Nginx обновляется.
