pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'aa3000/restaurantly'
        DOCKER_CREDENTIALS_ID = 'dockerhub-credentials'
        KUBE_CONFIG_CREDENTIALS_ID = 'kubeconfig'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        DOCKER_HOST = 'npipe:////./pipe/dockerDesktopLinuxEngine'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${IMAGE_TAG}")
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', DOCKER_CREDENTIALS_ID) {
                        docker.image("${DOCKER_IMAGE}:${IMAGE_TAG}").push()
                        docker.image("${DOCKER_IMAGE}:${IMAGE_TAG}").push('latest')
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(credentialsId: KUBE_CONFIG_CREDENTIALS_ID, variable: 'KUBECONFIG')
                ]) {
                    bat '''
                        kubectl apply -f k8s/deployment.yaml
                        kubectl apply -f k8s/service.yaml
                        kubectl set image deployment/restaurantly restaurantly=%DOCKER_IMAGE%:%IMAGE_TAG%
                        kubectl rollout status deployment/restaurantly --timeout=5m
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Published ${DOCKER_IMAGE}:${IMAGE_TAG} and deployed it to Kubernetes"
        }
        failure {
            echo 'CI/CD pipeline failed'
        }
    }
}
