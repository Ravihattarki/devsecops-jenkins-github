pipeline {
    agent any

    environment {
        IMAGE_NAME = "devsecops-web"
        CONTAINER_NAME = "devsecops-container"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/YOUR-GITHUB-USERNAME/devsecops-jenkins-github.git'
            }
        }

        stage('Source Security Scan') {
            steps {
                sh 'trivy fs --scanners vuln,misconfig,secret .'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Container Security Scan') {
            steps {
                sh 'trivy image --exit-code 1 --severity CRITICAL ${IMAGE_NAME}:${BUILD_NUMBER}'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                docker rm -f ${CONTAINER_NAME} || true
                docker run -d \
                --name ${CONTAINER_NAME} \
                -p 80:80 \
                ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check security scan and build logs.'
        }
    }
}