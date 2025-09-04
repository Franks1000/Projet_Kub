pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000" // Remplace par ton registre réel si besoin
        BACKEND_IMAGE = "${REGISTRY}/todo-backend"
        FRONTEND_IMAGE = "${REGISTRY}/todo-frontend"
        K8S_NAMESPACE = "todo-app"
    }

    stages {

        stage('Checkout') {
            steps {
                // Utilise Git pour cloner ton dépôt
                git branch: 'main', url: 'https://github.com/Franks1000/Projet_Kub.git'
                // Si le repo est privé, ajoute : credentialsId: 'mon-id'
            }
        }

        stage('Check Docker') {
            steps {
                echo "Vérification de Docker"
                sh 'docker version 28.1.1'
                sh 'docker ps'
            }
        }

        stage('Build Backend') {
            steps {
                echo "Construction de l'image backend"
                sh 'docker build -t ${BACKEND_IMAGE}:${BUILD_NUMBER} ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                echo "Construction de l'image frontend"
                sh 'docker build -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} ./frontend'
            }
        }

        stage('Push Images') {
            steps {
                echo "Push des images vers le registre"
                sh 'docker push ${BACKEND_IMAGE}:${BUILD_NUMBER}'
                sh 'docker push ${FRONTEND_IMAGE}:${BUILD_NUMBER}'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo "Déploiement sur Kubernetes"
                sh '''
                kubectl -n ${K8S_NAMESPACE} set image deployment/backend backend=${BACKEND_IMAGE}:${BUILD_NUMBER} || true
                kubectl -n ${K8S_NAMESPACE} set image deployment/frontend frontend=${FRONTEND_IMAGE}:${BUILD_NUMBER} || true
                kubectl rollout status deployment/backend -n ${K8S_NAMESPACE}
                kubectl rollout status deployment/frontend -n ${K8S_NAMESPACE}
                '''
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline exécuté avec succès !'
        }
        failure {
            echo '❌ Le pipeline a échoué.'
        }
    }
}
