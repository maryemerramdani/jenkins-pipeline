pipeline {
    agent any

    stages {

        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh """
                        mvn clean verify sonar:sonar \
                        -Dsonar.projectKey=jenkins-pipeline \
                        -Dsonar.projectName='jenkins-pipeline' \
                        -Dsonar.host.url=http://172.17.0.1:9000 \
                        -Dsonar.token=\${SONAR_TOKEN}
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
