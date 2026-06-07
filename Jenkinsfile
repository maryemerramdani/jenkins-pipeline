pipeline {
    agent any

    stages {

        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh """
                        docker run --rm \
                        -e SONAR_HOST_URL="http://172.17.0.1:9000" \
                        -e SONAR_TOKEN="\${SONAR_TOKEN}" \
                        -v "\$(pwd):/usr/src" \
                        sonarsource/sonar-scanner-cli \
                        -Dsonar.projectKey=jenkins-pipeline \
                        -Dsonar.projectName=jenkins-pipeline \
                        -Dsonar.sources=.
                    """
                }
            }
        }

        stage('Build') {
            steps { echo 'Build en cours...' }
        }

        stage('Test') {
            steps { echo 'Tests en cours...' }
        }

    }
}
