pipeline {
    agent any  

    environment {
        DOCKER_CREDS = 'dockerhub-afreen0510'
        REPO = 'afreen0510/login-frontends'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install & Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Build Docker image') {
            steps {
                script {
                    dockerImage = docker.build("${REPO}:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry("https://registry.hub.docker.com", DOCKER_CREDS) {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}

