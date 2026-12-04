
pipeline {
    agent any

    tools {
        nodejs 'NodeJS'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Magen Frontend Checkout Successful'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('magen-frontend') {
                    sh 'node --version'
                    sh 'npm --version'
                    sh 'npm ci'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('magen-frontend') {
                    sh 'npm run build'
                }
            }
        }
    }
}
