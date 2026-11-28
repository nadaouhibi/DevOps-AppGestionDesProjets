
pipeline {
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

        stage('Analyse SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
                            -Dsonar.projectKey=DevOps-AppGestionDesProjets \
                            -Dsonar.projectName=DevOps-AppGestionDesProjets
                        '''
                    }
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
mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
-Dsonar.projectKey=DevOps-AppGestionDesProjets \
-Dsonar.projectName=DevOps-AppGestionDesProjets
'''
            }
        }

        stage('Deploy on Kubernetes') {
            steps {
                sh '''
                    sudo -u nada /usr/bin/minikube kubectl -- set image deployment/backend-deployment "*=$BACKEND_IMAGE"
                    sudo -u nada /usr/bin/minikube kubectl -- set image deployment/frontend-deployment "*=$FRONTEND_IMAGE"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sudo -u nada /usr/bin/minikube kubectl -- rollout status deployment/backend-deployment --timeout=180s
                    sudo -u nada /usr/bin/minikube kubectl -- rollout status deployment/frontend-deployment --timeout=180s
                    sudo -u nada /usr/bin/minikube kubectl -- get pods
                    sudo -u nada /usr/bin/minikube kubectl -- get services
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application built, analyzed and deployed on Kubernetes!'
        }

        failure {
            echo 'ERROR: Pipeline failed. Check the stage logs.'
        }
    }
}

