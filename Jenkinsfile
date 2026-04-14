// Windows Jenkins için bat kullanıldı. Linux ajanında çalışacaksanız bat -> sh ve komut sözdizimini uyarlayın.

pipeline {
    agent any

    environment {
        IMAGE_NAME = 'ymg2-cicd-demo'
        CONTAINER_NAME = 'ymg2-cicd-demo'
        JAR_NAME = 'cicd-demo-0.0.1-SNAPSHOT.jar'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn -B clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                bat "docker build -t %IMAGE_NAME%:latest ."
            }
        }

        stage('Docker Deploy') {
            steps {
                bat(returnStatus: true, script: 'docker rm -f %CONTAINER_NAME%')
                bat 'docker run -d --name %CONTAINER_NAME% -p 8080:8080 %IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline tamamlandı. Uygulama: http://localhost:8080/'
        }
    }
}
