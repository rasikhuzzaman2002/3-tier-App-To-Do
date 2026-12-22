pipeline {
    agent any

    tools {
        nodejs 'Node18'
    }

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
        SONAR_TOKEN    = credentials('sonar-token')
        DOCKER_USER    = 'rasikhuzzaman'
        IMAGE_TAG      = "${BUILD_NUMBER}"
        GIT_REPO_URL   = "https://github.com"
    }

    stages {
        stage('1. Git Checkout') {
            steps {
                git branch: 'main', url: "${GIT_REPO_URL}"
            }
        }

        stage('2. SonarQube Code Scan') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    dir('Application-Code') {
                        sh """
                        ${scannerHome}/bin/sonar-scanner \
                          -Dsonar.projectKey=three-tier-app \
                          -Dsonar.projectName=three-tier-app \
                          -Dsonar.sources=frontend/src,backend \
                          -Dsonar.exclusions=**/node_modules/**,**/build/** \
                          -Dsonar.host.url=${SONAR_HOST_URL} \
                          -Dsonar.token=${SONAR_TOKEN}
                        """
                    }
                }
            }
        }

        stage('3. NPM Build') {
            steps {
                dir('Application-Code/backend') {
                    sh 'npm install'
                }
                dir('Application-Code/frontend') {
                    sh '''
                    npm install
                    CI=false NODE_OPTIONS="--openssl-legacy-provider" npm run build
                    '''
                }
            }
        }

        stage('4. Docker Build & Push') {
            steps {
                dir('Application-Code') {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        sh '''
                        echo "$PASS" | docker login -u "$USER" --password-stdin
                        docker build -t ${DOCKER_USER}/three-tier-backend:${IMAGE_TAG} ./backend
                        docker build -t ${DOCKER_USER}/three-tier-frontend:${IMAGE_TAG} ./frontend
                        docker push ${DOCKER_USER}/three-tier-backend:${IMAGE_TAG}
                        docker push ${DOCKER_USER}/three-tier-frontend:${IMAGE_TAG}
                        '''
                    }
                }
            }
        }

        stage('5. Deploy to EKS') {
            steps {
                sh """
                kubectl set image deployment/backend backend=${DOCKER_USER}/three-tier-backend:${IMAGE_TAG}
                kubectl set image deployment/frontend frontend=${DOCKER_USER}/three-tier-frontend:${IMAGE_TAG}
                kubectl rollout status deployment/frontend
                """
            }
        }
    }
}
