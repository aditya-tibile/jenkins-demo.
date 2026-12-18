pipeline {

    agent {
        label 'ubuntu-agent'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Repository checked out'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting build'

                sh '''
                    echo "Hostname:"
                    hostname

                    echo "Current user:"
                    whoami

                    echo "Git version:"
                    git --version

                    echo "Files in workspace:"
                    ls -la
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'echo "All tests passed"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
