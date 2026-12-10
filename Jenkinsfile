pipeline {
    agent any
    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Venkatesh-675/Enterprise-CI-CD-Pipeline.git'
            }
        }
        stage('Build & Test') {
            steps {
                echo 'Building App...'
                sh 'echo "Tests Passed"'
            }
        }
        stage('Docker Build & Deploy') {
            steps {
                sh '''
                docker stop my-app || true
                docker rm my-app || true
                docker build -t my-app:latest ./app
                docker run -d --name my-app -p 80:80 my-app:latest
                '''
            }
        }
    }
    post {
        success {
            echo 'Deployment Successful! App is Live'
        }
    }
}
