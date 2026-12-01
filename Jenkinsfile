
pipeline {
    agent any

    environment {
        JAVA_HOME = 'C:\\Users\\DELL\\AppData\\Local\\Programs\\Eclipse Adoptium\\jdk-17.0.7.7-hotspot'
        PATH = "C:\\Users\\DELL\\AppData\\Local\\Programs\\Eclipse Adoptium\\jdk-17.0.7.7-hotspot\\bin;${env.PATH}"
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {

        stage('Slack Build Started') {
            steps {
                slackSend(
                    channel: '#jenkins-builds',
                    color: 'warning',
                    message: "BUILD STARTED: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
                )
            }
        }

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Anuj1131/hello-maven.git'
            }
        }

        stage('Check Java and Maven') {
            steps {
                bat 'java -version'
                bat '"C:\\Program Files\\apache-maven-3.9.16\\bin\\mvn.cmd" -version'
            }
        }

        stage('Build') {
            steps {
                bat '"C:\\Program Files\\apache-maven-3.9.16\\bin\\mvn.cmd" -B clean compile'
            }
        }

        stage('Test') {
            steps {
                bat '"C:\\Program Files\\apache-maven-3.9.16\\bin\\mvn.cmd" -B test'
            }
            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml',
                        allowEmptyResults: true
                }
            }
        }

        stage('Package') {
            steps {
                bat '"C:\\Program Files\\apache-maven-3.9.16\\bin\\mvn.cmd" -B package -DskipTests'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar',
                fingerprint: true

            slackSend(
                channel: '#jenkins-builds',
                color: 'good',
                message: "BUILD SUCCESSFUL: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            )
        }

        failure {
            echo 'Build failed - check console output.'

            slackSend(
                channel: '#jenkins-builds',
                color: 'danger',
                message: "BUILD FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            )
        }
    }
}

