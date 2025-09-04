pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"  // remplace par DockerHub ou GHCR si besoin
        BACKEND_IMAGE = "${env.REGISTRY}/todo-backend"
        FRONTEND_IMAGE = "${env.REGISTRY}/todo-frontend"
        K8S_NAMESPACE = "todo-app"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Franks1000/Projet_Kub.git'
            }
        }

        stage('Build Backend') {
            steps {
                script {
                    sh 'docker build -t $BACKEND_IMAGE:$BUILD_NUMBER ./backend'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                script {
                    sh 'docker build -t $FRONTEND_IMAGE:$BUILD_NUMBER ./frontend'
                }
            }
        }

        stage('Push Images') {
            steps {
                script {
                    sh 'docker push $BACKEND_IMAGE:$BUILD_NUMBER'
                    sh 'docker push $FRONTEND_IMAGE:$BUILD_NUMBER'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    sh '''
                    kubectl -n $K8S_NAMESPACE set image deployment/backend backend=$BACKEND_IMAGE:$BUILD_NUMBER || true
                    kubectl -n $K8S_NAMESPACE set image deployment/frontend frontend=$FRONTEND_IMAGE:$BUILD_NUMBER || true
                    kubectl rollout status deployment/backend -n $K8S_NAMESPACE
                    kubectl rollout status deployment/frontend -n $K8S_NAMESPACE
                    '''
                }
            }
        }
    }
}
