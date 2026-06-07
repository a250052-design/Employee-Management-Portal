pipeline {
    agent any

    stages {

        stage('Test') {
            steps {
                bat 'dir'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t employee-portal .'
            }
        }

        stage('Run Container') {
            steps {
                bat '''
                docker stop employee-portal >nul 2>&1
                docker rm employee-portal >nul 2>&1
                docker run -d -p 8082:80 --name employee-portal employee-portal
                '''
            }
        }
    }
}