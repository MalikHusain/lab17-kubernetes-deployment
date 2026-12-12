
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'malikhusain/lab16-production-devops'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
        K8S_CREDENTIALS = 'lab17-kubeconfig'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies and Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r app/requirements.txt pytest
                    PYTHONPATH=app pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.IMAGE_TAG = "${BUILD_NUMBER}"
                }

                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${IMAGE_TAG} \
                      -f app/Dockerfile app
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${IMAGE_TAG}

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: "${K8S_CREDENTIALS}",
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        export KUBECONFIG

                        ansible-playbook \
                          -i localhost, \
                          -c local \
                          ansible/deploy-k8s.yml \
                          -e "image_repository=${IMAGE_NAME}" \
                          -e "image_tag=${IMAGE_TAG}" \
                          -e "kubeconfig_path=${KUBECONFIG}"

                        kubectl rollout status \
                          deployment/lab17-flask-deployment \
                          --namespace default \
                          --timeout=120s
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Lab 17 CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Lab 17 pipeline failed. Check the stage logs.'
        }
    }
}
