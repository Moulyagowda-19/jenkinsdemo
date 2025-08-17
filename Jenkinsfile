pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t jenkinsdemo:latest ."
                }
            }
        }
        stage('Run App') {
            steps {
                sh "docker run --rm jenkinsdemo:latest"
            }
        }
    }
}

