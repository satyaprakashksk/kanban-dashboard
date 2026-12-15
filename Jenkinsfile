pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        IMAGE_NAME = 'satyaprakash19/kanban-dashboard'
        IMAGE_TAG = "${BUILD_NUMBER}"
        CONTAINER_NAME = 'kanban-app'
        DOCKERHUB_CREDENTIALS = 'satyaprakash19'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build --pull \
                    -t "$IMAGE_NAME:$IMAGE_TAG" .
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image \
                    --scanners vuln,secret \
                    --severity HIGH,CRITICAL \
                    --exit-code 1 \
                    "$IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: env.DOCKERHUB_CREDENTIALS,
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKER_TOKEN" | \
                        docker login -u "$DOCKER_USER" --password-stdin

                        docker push "$IMAGE_NAME:$IMAGE_TAG"
                    '''
                }
            }
        }

        stage('Deploy and Validate') {
            steps {
                sh '''
                    docker pull "$IMAGE_NAME:$IMAGE_TAG"

                    if docker container inspect "${CONTAINER_NAME}-backup" >/dev/null 2>&1; then
                        echo "Existing backup found. Manual review required."
                        exit 1
                    fi

                    rollback() {
                        docker rm -f "$CONTAINER_NAME" || true

                        if docker container inspect "${CONTAINER_NAME}-backup" >/dev/null 2>&1; then
                            docker rename "${CONTAINER_NAME}-backup" "$CONTAINER_NAME"
                            docker start "$CONTAINER_NAME"
                        fi
                    }

                    if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker stop "$CONTAINER_NAME"
                        docker rename "$CONTAINER_NAME" "${CONTAINER_NAME}-backup"
                    fi

                    if ! docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        --memory 256m \
                        --memory-swap 256m \
                        --cpus 0.5 \
                        -p 80:8080 \
                        "$IMAGE_NAME:$IMAGE_TAG"; then
                        rollback
                        exit 1
                    fi

                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                        --format='{{.State.Health.Status}}' \
                        "$CONTAINER_NAME")

                        if [ "$STATUS" = "healthy" ] && \
                           curl -fsS http://127.0.0.1/ >/dev/null; then
                            echo "Deployment successful"
                            docker rm "${CONTAINER_NAME}-backup" || true
                            exit 0
                        fi

                        sleep 5
                    done

                    docker logs --tail 50 "$CONTAINER_NAME"
                    echo "Health check failed. Rolling back."
                    rollback
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console logs.'
        }
    }
}
