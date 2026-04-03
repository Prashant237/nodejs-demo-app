pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "pthombre77/nodejs-demo-app"
    }

    stages {

        stage('Clone Code') {
            steps {
                echo 'Cloning repo...'
                git 'https://github.com/pthombre77/nodejs-demo-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh "docker build -t $DOCKER_IMAGE ."
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo $PASS | docker login -u $USER --password-stdin"
                    sh "docker push $DOCKER_IMAGE"
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment step (optional)'
            }
        }
    }
}
