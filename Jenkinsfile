pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/bin:/usr/local/bin:${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/preethambs418/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                sh 'python3 -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }
        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}