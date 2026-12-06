pipeline {
    agent { label 'kubectl' }
    stages {
        stage('Deploy Web App') {
            steps {
                sh 'microk8s kubectl apply -f deployment.yaml -f service.yaml'
                sh 'microk8s kubectl rollout status deployment/webapp'
            }
        }
    }
}
