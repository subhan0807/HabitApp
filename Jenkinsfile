pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = 'subhan0807/habit-tracker'
        GITOPS_REPO = 'https://github.com/subhan0807/habitapp-gitops.git'
        SONAR_PROJECT_KEY = 'habit-tracker'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn -B sonar:sonar -Dsonar.projectKey=habit-tracker'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package Application') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${DOCKERHUB_REPO}:${IMAGE_TAG} .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKERHUB_REPO}:${IMAGE_TAG}
                        docker logout
                    '''
                }
            }
        }

        stage('Update GitOps Image') {
            steps {
                dir('gitops') {
                    checkout scmGit(
                        branches: [[name: '*/main']],
                        userRemoteConfigs: [[
                            url: "${GITOPS_REPO}",
                            credentialsId: 'github-gitops-token'
                        ]]
                    )

                    sh '''
                        sed -i "s|tag:.*|tag: \\"${IMAGE_TAG}\\"|" charts/habit-tracker/values.yaml
                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@localhost"
                        git add charts/habit-tracker/values.yaml
                        git commit -m "Deploy Habit Tracker image ${IMAGE_TAG}" || echo "No changes to commit"
                    '''

                    withCredentials([usernamePassword(
                        credentialsId: 'github-gitops-token',
                        usernameVariable: 'GH_USER',
                        passwordVariable: 'GH_TOKEN'
                    )]) {
                        sh '''
                            AUTH=$(printf "%s" "$GH_USER:$GH_TOKEN" | base64 -w0)
                            git -c http.extraheader="AUTHORIZATION: basic $AUTH" push origin HEAD:main
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'GUVI Project-05 CI pipeline completed.'
        }
    }
}
