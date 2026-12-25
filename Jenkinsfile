pipeline {
    agent any
    tools {
        jdk 'jdk-17'
        nodejs 'node-js'
    }
    environment {
        SCANNER_HOME   = tool 'sonar'
        IMAGE_NAME     = 'sadik18/foodie'
        IMAGE_TAG      = "${env.BUILD_NUMBER}"        
        IMAGE_FULL     = "${IMAGE_NAME}:${IMAGE_TAG}" 
        CONTAINER_NAME = 'foodie-c2'
        APP_PORT       = '3000'
    }
    stages {
        stage('cleanWS') {
            steps {
                cleanWs()
            }
        }
        stage('Code') {
            steps {
                git 'https://github.com/G-Sadik/foodie-project.git'
            }
        }
        stage('QAT') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh """$SCANNER_HOME/bin/sonar-scanner \
                    -Dsonar.projectName=foodie \
                    -Dsonar.projectKey=foodie"""
                }
            }
        }
        stage('install-dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('dp-check') {
            steps {
                dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit', nvdCredentialsId: 'nvd-key', odcInstallation: 'dp-check'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage('trivy-fs') {
            steps {
                sh 'trivy fs . > trivyfs.txt'
            }
        }
        stage('image-build') {
            steps {
                sh "docker build -t ${IMAGE_FULL} ."
            }
        }
        stage('image-scan') {
            steps {
                sh "trivy image ${IMAGE_FULL}"
            }
        }
        stage('image-push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh "docker push ${IMAGE_FULL}"
                    }
                }
            }
        }
        stage('deploy-container') {
            steps {
                sh "docker rm ${CONTAINER_NAME} -f  || true"
                sh "docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:${APP_PORT} ${IMAGE_FULL}"
            }
        }
    }
}
