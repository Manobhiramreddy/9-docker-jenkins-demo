pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = 'docker-hub-creds'
        DOCKER_IMAGE = 'manobhiramreddy/docker-jenkins-demo'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                bat """
                docker build -t %DOCKER_IMAGE%:%BUILD_NUMBER% .
                docker tag %DOCKER_IMAGE%:%BUILD_NUMBER% %DOCKER_IMAGE%:latest
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKERHUB_CREDENTIALS}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat """
                    echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                    docker push %DOCKER_IMAGE%:%BUILD_NUMBER%
                    docker push %DOCKER_IMAGE%:latest
                    docker logout
                    """
                }
            }
        }
    }

    post {
        always {
            bat """
            docker rmi %DOCKER_IMAGE%:%BUILD_NUMBER% || exit 0
            docker rmi %DOCKER_IMAGE%:latest || exit 0
            """
        }
    }
}
