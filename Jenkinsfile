pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting project from Git'
            }
        }

        stage('Setup') {
            steps {
                bat 'docker --version'
                bat 'git --version'
            }
        }

        stage('Build') {
            steps {
                bat 'docker build -t taskflow:1.0 .'
            }
        }

        stage('Run Docker') {
            steps {
                bat 'docker rm -f taskflow'
                bat 'docker run -d --name taskflow -p 8081:80 taskflow:1.0'
            }
        }

        stage('Smoke Test') {
            steps {
                bat 'curl.exe -f http://localhost:8081'
                echo 'Smoke Test: Passed'
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo 'Preparing artifacts'
            }
        }
    }
}