pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Клонируем репозиторий...'
                checkout scm
            }
        }

        stage('Install') {
            steps {
                echo 'Ставим зависимости...'
                sh 'python3 -m pip install --user --break-system-packages -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Запускаем тесты...'
                sh 'python3 -m pytest -v'
            }
        }
    }
}
