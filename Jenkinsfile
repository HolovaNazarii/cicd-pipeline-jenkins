// Multibranch pipeline "CICD" - the same Jenkinsfile is used in the main and dev branches.
// Stages: Checkout -> Lint Dockerfile -> Build -> Test -> Build Docker image
//         -> Scan image -> Push image -> Deploy (triggers Deploy_to_main / Deploy_to_dev)

pipeline {
    agent any

    tools {
        nodejs 'node'            // NodeJS 7.8.0 from Manage Jenkins -> Tools
    }

    options {
        skipDefaultCheckout()    // checkout is done in its own stage
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    environment {
        IMAGE_TAG       = 'v1.0'
        DOCKERHUB_CREDS = 'dockerhub-creds'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    // Conditional logic: environment, port and image name depend on the branch
                    if (env.BRANCH_NAME == 'main') {
                        env.APP_ENV  = 'main'
                        env.APP_PORT = '3000'
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.APP_ENV  = 'dev'
                        env.APP_PORT = '3001'
                    } else {
                        error "Branch ${env.BRANCH_NAME} is not deployed (only main and dev)"
                    }
                    env.IMAGE_NAME = "node${env.APP_ENV}"
                    echo "Branch: ${env.BRANCH_NAME} | env: ${env.APP_ENV} | port: ${env.APP_PORT} | image: ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                }
            }
        }

        stage('Lint Dockerfile') {
            steps {
                // Hadolint fails the build only on errors; warnings are shown in the log
                sh 'docker run --rm -i -e HADOLINT_FAILURE_THRESHOLD=error hadolint/hadolint < Dockerfile'
            }
        }

        stage('Build') {
            steps {
                sh 'node --version && npm --version'
                sh 'npm install'
            }
        }

        stage('Test') {
            environment {
                CI = 'true'      // react-scripts test runs once instead of watch mode
            }
            steps {
                sh 'npm test'
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
                sh 'docker images ${IMAGE_NAME}'
            }
        }

        stage('Scan image (Trivy)') {
            steps {
                // report only (--exit-code 0): the build does not fail because of vulnerabilities
                sh '''
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache-$APP_ENV:/root/.cache/ \
                        aquasec/trivy:latest image --exit-code 0 \
                        --scanners vuln --severity HIGH,CRITICAL --no-progress \
                        $IMAGE_NAME:$IMAGE_TAG > trivy-report.txt
                    echo "Vulnerability Report (summary):"
                    grep -E "^Total:|\\((debian|node-pkg)\\)" trivy-report.txt || true
                    echo "Full report: trivy-report.txt in the build artifacts"
                '''
                archiveArtifacts artifacts: 'trivy-report.txt', allowEmptyArchive: true
            }
        }

        stage('Push image') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKERHUB_CREDS,
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker tag $IMAGE_NAME:$IMAGE_TAG $DH_USER/$IMAGE_NAME:$IMAGE_TAG
                        docker tag $IMAGE_NAME:$IMAGE_TAG $DH_USER/$IMAGE_NAME:build-$BUILD_NUMBER
                        docker push $DH_USER/$IMAGE_NAME:$IMAGE_TAG
                        docker push $DH_USER/$IMAGE_NAME:build-$BUILD_NUMBER
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                // Deploy_to_main or Deploy_to_dev pulls the image from Docker Hub and runs it
                build job: "/Deploy_to_${env.APP_ENV}",
                      parameters: [string(name: 'IMAGE_TAG', value: env.IMAGE_TAG)],
                      wait: true
                echo "Deployed: http://localhost:${env.APP_PORT}"
            }
        }
    }

    post {
        always {
            deleteDir()   // clean the workspace after every build
        }
    }
}
