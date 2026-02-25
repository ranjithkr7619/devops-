pipeline {
    agent any

    environment {
        IMAGE_NAME = "ranjithkr2002/cicd-app:${BUILD_NUMBER}"
        DOCKER_CREDS = credentials('dockerhub-creds')
    }

    stages {

        stage('1. Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ranjithkr7619/devops-.git'
            }
        }

        stage('2. Docker Build') {
            steps {
                sh '''
                docker build -t $IMAGE_NAME .
                docker tag $IMAGE_NAME yourdockerhubusername/cicd-app:latest
                '''
            }
        }

        stage('3. Docker Login') {
            steps {
                sh '''
                echo $DOCKER_CREDS_PSW | docker login -u $DOCKER_CREDS_USR --password-stdin
                '''
            }
        }

        stage('4. Docker Push') {
            steps {
                sh '''
                docker push $IMAGE_NAME
                docker push ranjithkr2002/cicd-app:latest
                '''
            }
        }

        stage('5. Deploy Container') {
            steps {
                sh '''
                docker stop app || true
                docker rm app || true
                docker run -d -p 80:80 --name app ranjithkr2002/cicd-app:latest
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline Completed Successfully 🚀"
        }
        failure {
            echo "Pipeline Failed ❌"
        }
    }
}
