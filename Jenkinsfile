
pipeline {
    agent any

    stages {
        stage('GitHub Checkout') {
            steps {
                echo 'GitHub checkout successful'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('JUnit Testing') {
            steps {
                bat 'mvn test'
            }
        }
    }
}
