pipeline {
    agent any
    triggers {
        pollSCM('H/2 * * * *')   // check the repo every ~2 minutes
    }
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
        stage('Build') {
            steps {
                sh 'echo "building version ${BUILD_NUMBER}" > build.txt'
                sh 'cat build.txt'
            }
        }
    }
    post {
        success { echo 'All green' }
        failure { echo 'Something failed' }
    }
}
