pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    parameters {
        string(name: 'APP_NAME', defaultValue: 'calculator')
        string(name: 'REPO_URL', defaultValue: 'https://github.com/mbsb-413/calculator-app.git')
        string(name: 'APP_PORT', defaultValue: '18081')
    }

    stages {
        stage('Validate') {
            steps {
                script {
                    if (!(params.APP_NAME ==~ /[a-z][a-z0-9-]*/)) {
                        error('Некорректное имя приложения')
                    }

                    if (!params.REPO_URL.trim()) {
                        error('Не указан репозиторий')
                    }

                    if (!(params.APP_PORT ==~ /[1-9][0-9]{3,4}/)
                        || params.APP_PORT.toInteger() < 1024
                        || params.APP_PORT.toInteger() > 65535) {
                        error('Некорректный порт')
                    }
                }

                sh '''
                    current=$(docker port "dream-app-$APP_NAME" 8080/tcp 2>/dev/null || true)

                    if [ "$current" != "127.0.0.1:$APP_PORT" ] && ss -H -ltn "sport = :$APP_PORT" | grep -q .; then
                        echo "Порт $APP_PORT уже занят"
                        exit 1
                    fi
                '''
            }
        }

        stage('Checkout') {
            steps {
                deleteDir()
                sh 'git clone --depth 1 -- "$REPO_URL" .'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t "dream-app-$APP_NAME" .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    if docker inspect --type container "dream-app-$APP_NAME" > /dev/null 2>&1; then
                        docker rm -f "dream-app-$APP_NAME"
                    fi

                    docker run -d --name "dream-app-$APP_NAME" --restart unless-stopped -p "127.0.0.1:$APP_PORT:8080" "dream-app-$APP_NAME"
                '''
            }
        }

        stage('Configure Nginx') {
            steps {
                sh '''
                    echo "location /$APP_NAME/ {
                        proxy_pass http://127.0.0.1:$APP_PORT/;
                    }" > "/var/lib/jenkins/dream-routes/$APP_NAME.conf"

                    docker exec dream-nginx nginx -t
                    docker exec dream-nginx nginx -s reload
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'curl --fail --retry 5 --retry-delay 1 "http://127.0.0.1:8090/$APP_NAME/"'
            }
        }
    }

    post {
        success {
            echo 'Приложение успешно развёрнуто'
        }
        failure {
            echo 'Ошибка развёртывания приложения'
        }
    }
}
