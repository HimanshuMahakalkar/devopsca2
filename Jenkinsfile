pipeline {
    agent any

    options {
        timestamps()
    }

    tools {
        maven 'Maven 3.9.11'
        jdk 'JDK 17'
    }

    stages {
        stage('Set up Java and Maven') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
            }
        }

        stage('Run Selenium Tests') {
            steps {
                bat '''
                    cd "C:\\Users\\satya\\OneDrive\\Documents\\SIT\\DevOps\\CAII"
                    mvn -B clean test
                '''
            }
        }
    }

    post {
        always {
            junit 'C:\\Users\\satya\\OneDrive\\Documents\\SIT\\DevOps\\CAII\\target\\surefire-reports\\*.xml'
            archiveArtifacts artifacts: 'C:\\Users\\satya\\OneDrive\\Documents\\SIT\\DevOps\\CAII\\target\\surefire-reports\\*.xml', fingerprint: true
        }
    }
}
