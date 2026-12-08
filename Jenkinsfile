pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t hello-python:ci .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm hello-python:ci'
            }
        }
    }
}
