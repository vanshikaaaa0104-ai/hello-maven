pipeline {
    agent any

    stages {

        stage('Hello') {
            steps {
                echo 'Hello Jenkins!'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Run Java Program') {
            steps {
                bat 'java -cp target/classes com.example.App'
            }
        }

    }

    post {
        success {
            echo 'Build Successful!'
        }

        failure {
            echo 'Build Failed!'
        }
    }
}
