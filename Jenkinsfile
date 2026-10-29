pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Magen Frontend'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('frontend') {
                    bat 'npm ci'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    bat 'npm run build'
                }
            }
        }
    }
}