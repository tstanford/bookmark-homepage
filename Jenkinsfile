pipeline {
    agent none
    environment {
        DOCKERHUB_CREDENTIALS = 'dockerHubCredentials'
        KUBECONFIG = '/var/jenkins_home/.kube/config'
        IMAGE_NAME = 'bookmark-homepage'
        IMAGE_TAG = "1.0.${BUILD_NUMBER}"
        HOME = "${env.WORKSPACE}"
    }

    options {
        buildDiscarder(logRotator(
            daysToKeepStr: '30',
            numToKeepStr: '10'
        ))
    }

    stages {
        stage('Build') {
            agent {
                dockerfile {
                    dir 'build_image'
                    additionalBuildArgs '--no-cache --pull'     // <-- Uncomment this line to force a rebuild of the Docker image
                }
            }

            steps {
                sh "mkdir -p $HOME"
                sh 'rm -rf build'
                sh 'rm -rf dist'
                sh 'rm -f package-lock.json'
                sh 'rm -f yarn.lock'
                sh 'yarn install'
                sh 'yarn lint'
                sh 'yarn build'
            }
        }
        stage('Test') {
            agent {
                dockerfile {
                    dir 'build_image'
                }
            }

            steps {
                sh 'yarn install'
                //sh 'CI=true yarn test'
            }
        }

        stage('Create git tag') {
            agent any
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'sparky', keyFileVariable: 'SSH_KEY')]) {
                    sh """
                        git config user.email "jenkins@example.com"
                        git config user.name "Jenkins CI"

                        git tag ${IMAGE_TAG}

                        GIT_SSH_COMMAND='ssh -i \$SSH_KEY -o StrictHostKeyChecking=no' git push origin ${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: DOCKERHUB_CREDENTIALS, usernameVariable: 'DOCKERHUB_USERNAME', passwordVariable: 'DOCKERHUB_PASSWORD')]) {
                        docker.withRegistry('https://hub.docker.com/') {
                            sh "docker login -u ${DOCKERHUB_USERNAME} -p ${DOCKERHUB_PASSWORD}"
                            sh "docker build -t ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${IMAGE_TAG} ."
                            sh "docker push ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${IMAGE_TAG}"
                            sh "docker rmi ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${IMAGE_TAG}"
                        }
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            agent any
            steps {
                script {
                    withEnv(["KUBECONFIG=${KUBECONFIG}"]) {
                        //sh 'curl https://get.helm.sh/helm-v3.19.0-linux-amd64.tar.gz | tar zxf - '
                        sh "helm upgrade --install bookmark-homepage ./chart --namespace bookmark-homepage --create-namespace --set image.tag=${IMAGE_TAG}"
                    }
                }
            }
        }
    }
}
