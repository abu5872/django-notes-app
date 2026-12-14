pipeline {
    agent any

    environment {
        IMAGE_NAME = "${DOCKERHUB_USER}/django-notes-app"
        IMAGE_TAG  = "build-${BUILD_NUMBER}"
    }

    stages {
        stage('Clone Repo') {
            steps {
                echo 'GitHub se code la rahe hain...'
                git branch: 'main', url: 'https://github.com/abu5872/django-notes-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Docker image build kar rahe hain...'
                sh '''
                    docker build -t $IMAGE_NAME:$IMAGE_TAG -t $IMAGE_NAME:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Docker Hub pe push kar rahe hain...'
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $IMAGE_NAME:$IMAGE_TAG
                        docker push $IMAGE_NAME:latest
                    '''
                }
            }
        }

        stage('Deploy Dev (Port 8001)') {
            steps {
                echo 'Dev environment deploy kar rahe hain...'
                sh '''
                    docker stop notes-dev  || true
                    docker rm   notes-dev  || true
                    docker run -d --name notes-dev -p 8001:8000 \
                        -e DB_NAME=db.sqlite3 \
                        -e DB_USER= \
                        -e DB_PASSWORD= \
                        -e DB_HOST= \
                        -e DB_PORT= \
                        $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Deploy Staging (Port 8002)') {
            steps {
                echo 'Staging environment deploy kar rahe hain...'
                sh '''
                    docker stop notes-staging || true
                    docker rm   notes-staging || true
                    docker run -d --name notes-staging -p 8002:8000 \
                        -e DB_NAME=db.sqlite3 \
                        -e DB_USER= \
                        -e DB_PASSWORD= \
                        -e DB_HOST= \
                        -e DB_PORT= \
                        $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }
    }
}
