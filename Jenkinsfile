pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/poonamumare05-lang/multiwebapp.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Multi Web Application'
                sh 'ls -la'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment completed'
            }
        }
    }
}
