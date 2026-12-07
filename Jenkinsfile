
pipeline {
    agent any

    stages {

        stage('GitHub Checkout') {
            steps {
                checkout scm
                echo 'GitHub code downloaded successfully'
            }
        }

        stage('Python Validation') {
            steps {
                sh 'python3 -m py_compile python.py'
                echo 'Python code is valid'
            }
        }

        stage('Docker Check') {
            steps {
                sh 'docker --version'
            }
        }
    }
}
