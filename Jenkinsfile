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
            description: 'Искусственно завершить тесты ошибкой, чтобы проверить остановку Pipeline'
        )
        booleanParam(
            name: 'SIMULATE_DEPLOY_FAILURE',
            defaultValue: false,
            description: 'Использовать неправильное имя Deployment для проверки обработки ошибки Deploy'
        )
    }

    environment {
        IMAGE_NAME = 'fitness-server'
        DEPLOYMENT_NAME = 'fitness-server'
        CONTAINER_NAME = 'server'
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
                // Тестовый проект — консольный runner, которому нужны сервер и обе БД.
                sh 'docker compose build server'
                sh 'docker compose up -d db-primary db-replica server'
                script {
                    String failureFlag = params.SIMULATE_TEST_FAILURE ? '1' : '0'
                    withEnv(["FORCE_TEST_FAILURE=${failureFlag}"]) {
                        sh 'docker compose --profile test run --build --rm integration-test'
                    }
                }
            }
        }

        stage('Package') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} --build-arg APP_PROJECT=Server .'
                sh 'docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER} >/dev/null'
            }
        }

        stage('Deploy') {
            steps {
                sh 'test "$(kubectl config current-context)" = "minikube"'
                sh '''kubectl create configmap fitness-config \
                    --from-literal=APP_MODE=kubernetes \
                    --from-literal=APP_VERSION=${BUILD_NUMBER} \
                    --dry-run=client -o yaml | kubectl apply -f -'''
                sh 'kubectl set env deployment/${DEPLOYMENT_NAME} --from=configmap/fitness-config --overwrite'
                sh 'minikube image load ${IMAGE_NAME}:${BUILD_NUMBER}'

                script {
                    String targetDeployment = params.SIMULATE_DEPLOY_FAILURE ? 'fitness-server-does-not-exist' : env.DEPLOYMENT_NAME
                    sh "kubectl set image deployment/${targetDeployment} ${env.CONTAINER_NAME}=${env.IMAGE_NAME}:${env.BUILD_NUMBER}"
                }

                sh 'kubectl rollout status deployment/${DEPLOYMENT_NAME} --timeout=180s'
                sh 'kubectl get deployment ${DEPLOYMENT_NAME} -o wide'
                sh 'kubectl get pods -l app=${DEPLOYMENT_NAME} -o wide'
            }
        }
    }

    post {
        always {
            sh 'docker compose down --remove-orphans || true'
        }
    }
}
