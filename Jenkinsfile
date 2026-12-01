pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'mkdir -p build'
                sh 'cp index.html build/'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application...'
                sh 'test -f build/index.html'
                sh 'grep -q "My CI/CD Application" build/index.html'
                echo 'Tests passed!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                sh 'mkdir -p /tmp/deployed-app'
                sh 'cp build/index.html /tmp/deployed-app/'
                echo 'Deployment successful!'
            }
        }
    }
}
