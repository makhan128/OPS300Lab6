pipeline {
    agent { label 'kubectl' }
    stages {
        stage('Deploy to MicroK8s') {
            steps {
                sh 'microk8s kubectl apply -f deployment.yaml'
                sh 'microk8s kubectl rollout status deployment/webapp'
            }
        }
    }
}
