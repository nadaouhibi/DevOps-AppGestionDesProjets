pipeline {
// Test automatique Jenkins - version 1
    agent any

    environment {
        BACKEND_IMAGE = "backend-app:${BUILD_NUMBER}"
        FRONTEND_IMAGE = "frontend-app:${BUILD_NUMBER}"
    }

    stages {

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t $BACKEND_IMAGE ./backend'
                sh 'docker build -t $FRONTEND_IMAGE ./frontend'
            }
        }

        stage('Load Images into Minikube') {
            steps {
                sh '''
                    sudo -u nada minikube image load $BACKEND_IMAGE
                    sudo -u nada minikube image load $FRONTEND_IMAGE
                '''
            }
        }

        stage('Deploy on Kubernetes') {
            steps {
                sh '''
                    sudo -u nada minikube kubectl -- set image deployment/backend-deployment "*=$BACKEND_IMAGE"
                    sudo -u nada minikube kubectl -- set image deployment/frontend-deployment "*=$FRONTEND_IMAGE"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sudo -u nada minikube kubectl -- rollout status deployment/backend-deployment --timeout=180s
                    sudo -u nada minikube kubectl -- rollout status deployment/frontend-deployment --timeout=180s
                    sudo -u nada minikube kubectl -- get pods
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application built, deployed and verified on Kubernetes!'
        }

        failure {
            echo 'ERROR: Pipeline failed. Check the stage logs.'
        }
    }
}
