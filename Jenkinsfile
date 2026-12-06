
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    parameters {
        booleanParam(
            name: 'SIMULATE_TEST_FAILURE',
            defaultValue: false,
            description: 'Искусственно завершить тесты ошибкой'
        )

        booleanParam(
            name: 'SIMULATE_DEPLOY_FAILURE',
            defaultValue: false,
            description: 'Имитировать ошибку развертывания'
        )
    }

    environment {
        IMAGE_NAME = 'fitness-server'
        DEPLOYMENT_NAME = 'fitness-server'
        CONTAINER_NAME = 'server'

        // Окружение Jenkins
        MINIKUBE_HOME = '/var/lib/jenkins/.minikube'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git rev-parse --short HEAD'
            }
        }

        stage('Restore') {
            steps {
                sh 'dotnet restore 1lab.sln'
            }
        }

        stage('Build') {
            steps {
                sh 'dotnet build 1lab.sln --configuration Release --no-restore'
            }
        }

        stage('Test') {
            steps {
                // Уникальное имя Compose-проекта для каждой сборки.
                // Благодаря этому тесты получают отдельные БД и тома.
                sh 'docker compose -p riot-cicd-${BUILD_NUMBER} build server'

                sh 'docker compose -p riot-cicd-${BUILD_NUMBER} up -d db-primary db-replica server'

                script {
                    String failureFlag =
                        params.SIMULATE_TEST_FAILURE ? '1' : '0'

                    withEnv(["FORCE_TEST_FAILURE=${failureFlag}"]) {
                        sh '''
                            docker compose -p riot-cicd-${BUILD_NUMBER} \
                                --profile test run --build --rm integration-test
                        '''
                    }
                }
            }
        }

        stage('Package') {
            steps {
                sh '''
                    docker build \
                        -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                        --build-arg APP_PROJECT=Server .
                '''

                sh 'docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER} >/dev/null'
            }
        }

        stage('Deploy') {
            steps {
                // Проверяем, что подключён именно Minikube.
                sh 'test "$(kubectl config current-context)" = "minikube"'

                // Создаём или обновляем ConfigMap.
                sh '''
                    kubectl create configmap fitness-config \
                        --from-literal=APP_MODE=kubernetes \
                        --from-literal=APP_VERSION=${BUILD_NUMBER} \
                        --dry-run=client -o yaml | kubectl apply -f -
                '''

                // Передаём настройки в Deployment.
                sh '''
                    kubectl set env deployment/${DEPLOYMENT_NAME} \
                        --from=configmap/fitness-config \
                        --overwrite
                '''

                // Передаём Docker-образ в Minikube.
                sh 'minikube image load ${IMAGE_NAME}:${BUILD_NUMBER}'

                // Обновляем образ Deployment.
                script {
                    String targetDeployment =
                        params.SIMULATE_DEPLOY_FAILURE
                            ? 'fitness-server-does-not-exist'
                            : env.DEPLOYMENT_NAME

                    sh """
                        kubectl set image \
                            deployment/${targetDeployment} \
                            ${env.CONTAINER_NAME}=${env.IMAGE_NAME}:${env.BUILD_NUMBER}
                    """
                }

                // Ждём завершения обновления.
                sh '''
                    kubectl rollout status \
                        deployment/${DEPLOYMENT_NAME} \
                        --timeout=180s
                '''

                // Проверяем Deployment и Pods.
                sh 'kubectl get deployment ${DEPLOYMENT_NAME} -o wide'
                sh 'kubectl get pods -l app=${DEPLOYMENT_NAME} -o wide'
            }
        }
    }

    post {
        always {
            // Удаляем только тестовое окружение текущей сборки.
            // Томá PostgreSQL предыдущих запусков не затрагиваются.
            sh '''
                docker compose -p riot-cicd-${BUILD_NUMBER} \
                    down --volumes --remove-orphans || true
            '''
        }

        success {
            echo 'CI/CD Pipeline успешно завершён!'
        }

        failure {
            echo 'Pipeline завершился с ошибкой. Проверь Console Output.'
        }
    }
}
