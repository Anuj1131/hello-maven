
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
