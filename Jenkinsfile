pipeline {
    agent any
    tools {
        jdk 'jdk-17'
        nodejs 'node-js'
    }
    environment {
        SCANNER_HOME = tool 'sonar'
        IMAGE = 'sadik18/foodie:1'
    }
    stages {
        stage('Clean') {
            steps { cleanWs() }
        }
        stage('Code') {
            steps { git 'https://github.com/ramyachetty/zomato-project1.git' }
        }
        stage('Sonar Scan') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=foodie -Dsonar.projectKey=foodie'
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: false
                }
            }
        }
        stage('Install Dependencies') {
            steps { sh 'npm install' }
        }
        stage('Dependency Check') {
            steps {
                dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit',
                    nvdCredentialsId: 'nvd-key', odcInstallation: 'dp-check'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage('Trivy File Scan') {
            steps { sh 'trivy fs . > trivyfs.txt' }
        }
        stage('Build Image') {
            steps { sh 'docker build -t $IMAGE .' }
        }
        stage('Trivy Image Scan') {
            steps { sh 'trivy image $IMAGE' }
        }
        stage('Push Image') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh 'docker push $IMAGE'
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker rm -f foodie || true'
                sh 'docker run -d --name foodie -p 3000:3000 $IMAGE'
            }
        }
    }
}
