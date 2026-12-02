pipeline {
    agent any

    environment {
        IMAGE_NAME = 'abode-webapp'
    }

    stages {

        stage('Job1 - Build') {
            steps {
                echo 'Building Docker Image'

                sh 'docker build -t abode-webapp .'
            }
        }

        stage('Job2 - Test') {
            steps {
                echo 'Testing Application'

                sh '''
                    docker rm -f abode-test || true

                    docker run -d \
                      --name abode-test \
                      -p 8081:80 \
                      abode-webapp

                    sleep 5

                    curl --fail http://localhost:8081/

                    docker rm -f abode-test
                '''
            }
        }

        stage('Job3 - Prod') {
            when {
                branch 'master'
            }

            steps {
                echo 'Deploying to Production'

                sh '''
                    docker rm -f abode-prod || true

                    docker run -d \
                      --restart unless-stopped \
                      --name abode-prod \
                      -p 80:80 \
                      abode-webapp
                '''
            }
        }
    }
}
