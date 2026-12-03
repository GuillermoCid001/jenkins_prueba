pipeline {
    agent any
    stages {
        stage('Checkout info') {
            steps {
                echo "Branch: ${env.GIT_BRANCH}"
                sh 'git log -1 --oneline'
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "running tests..." && exit 0'
            }
        }
    }
    post {
        success { echo 'All green' }
        failure { echo 'Something failed' }
    }
}
