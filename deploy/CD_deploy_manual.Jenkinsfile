// Pipeline "CD_deploy_manual" - started manually with "Build with Parameters".
// Deploys the chosen image tag to the chosen environment (main -> port 3000, dev -> port 3001).
// Only the container of the selected environment is replaced.

pipeline {
    agent any

    parameters {
        choice(name: 'ENV', choices: ['main', 'dev'], description: 'Target environment')
        string(name: 'IMAGE_TAG', defaultValue: 'v1.0', description: 'Docker image tag (e.g. v1.0 or build-12)')
    }

    stages {
        stage('Prepare') {
            steps {
                script {
                    // params are empty on the very first run, so fall back to the defaults
                    env.APP_ENV    = params.ENV ?: 'main'
                    env.TAG        = params.IMAGE_TAG ?: 'v1.0'
                    env.APP_PORT   = (env.APP_ENV == 'main') ? '3000' : '3001'
                    env.IMAGE_NAME = "node${env.APP_ENV}"
                    env.CONTAINER  = "app-${env.APP_ENV}"
                    currentBuild.description = "${env.APP_ENV} : ${env.TAG}"
                    echo "Deploying ${env.IMAGE_NAME}:${env.TAG} to ${env.APP_ENV} on port ${env.APP_PORT}"
                }
            }
        }

        stage('Pull image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh 'docker pull $DH_USER/$IMAGE_NAME:$TAG'
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        docker rm -f $CONTAINER 2>/dev/null || true
                        docker run -d --name $CONTAINER --restart unless-stopped \
                            --expose 3000 -p $APP_PORT:3000 $DH_USER/$IMAGE_NAME:$TAG
                    '''
                }
            }
        }

        stage('Smoke test') {
            steps {
                sh '''
                    for i in $(seq 1 45); do
                        if curl -sf http://localhost:$APP_PORT > /dev/null; then
                            echo "App is up: http://localhost:$APP_PORT"
                            exit 0
                        fi
                        sleep 2
                    done
                    echo "App did not respond on port $APP_PORT"
                    docker logs --tail 50 $CONTAINER
                    exit 1
                '''
            }
        }
    }
}
