
pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Anuj1131/hello-maven.git'
            }
        }

        stage('Check Java and Maven') {
            steps {
                bat 'java -version'
                bat '"C:\\Maven\\apache-maven-3.9.16\\bin\\mvn.cmd" -version'
            }
        }

        stage('Build') {
            steps {
                bat '"C:\\Maven\\apache-maven-3.9.16\\bin\\mvn.cmd" -B clean compile'
            }
        }

        stage('Test') {
            steps {
                bat '"C:\\Maven\\apache-maven-3.9.16\\bin\\mvn.cmd" -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                bat '"C:\\Maven\\apache-maven-3.9.16\\bin\\mvn.cmd" -B package -DskipTests'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar',
                fingerprint: true
        }
        failure {
            echo 'Build failed - check console output.'
        }
    }
}
