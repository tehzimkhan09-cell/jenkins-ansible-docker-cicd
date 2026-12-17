pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out'
            }
        }

        stage('Ansible Validation') {
            steps {
                sh 'ansible-playbook --syntax-check ansible/deploy.yml'
            }
        }

        stage('Build and Deploy') {
            steps {
                sh '''
                ansible-playbook ansible/deploy.yml \
                --extra-vars "image_tag=${BUILD_NUMBER}"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://host.docker.internal:8081'
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }

        failure {
            echo 'Deployment failed. Check logs.'
        }
    }
}
