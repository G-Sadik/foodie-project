pipeline {
    agent any
    tools {
        jdk 'jdk-17'
        nodejs 'node-js'
    }
    environment {
        SCANNER_HOME = tool 'sonar'
    }
    stages {
        stage('cleanWS') {
            steps {
                cleanWs()
            }
        }
        stage('Code') {
            steps {
                git 'https://github.com/ramyachetty/zomato-project1.git'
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
        stage('image-build') {
            steps {
                sh 'docker build -t sadik18/foodie:2 .'
            }
        }
        stage('trivy-fs') {
            steps {
                sh 'trivy fs . > trivyfs.txt'
            }
        }
        stage('image-scan') {
            steps {
                sh 'trivy image sadik18/foodie:2'
            }
        }
        stage('image-push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh 'docker push sadik18/foodie:2'
                    }
                }
            }
        }
        stage('deploy-container') {
            steps {
                sh 'docker run -itd --name foodie-v1 -p 3000:3000 sadik18/foodie:2'
            }
        }
    }
}
