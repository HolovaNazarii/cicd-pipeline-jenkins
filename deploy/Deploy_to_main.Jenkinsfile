// Pipeline "Deploy_to_main" - triggered at the end of the CICD multibranch pipeline (branch main).
// Pulls nodemain from Docker Hub and runs it on port 3000. Only the main container is replaced.

pipeline {
    agent any

    parameters {
        string(name: 'IMAGE_TAG', defaultValue: 'v1.0', description: 'Docker image tag to deploy')
    }

    environment {
        APP_ENV    = 'main'
        APP_PORT   = '3000'
        IMAGE_NAME = 'nodemain'
        // params are empty on the very first run, so fall back to the default tag
        TAG        = "${params.IMAGE_TAG ?: 'v1.0'}"
        CONTAINER  = 'app-main'
    }

    stages {
        stage('Pull image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    // pull first, so the old container keeps running while the image downloads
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
                // the React dev server needs some time to compile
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
