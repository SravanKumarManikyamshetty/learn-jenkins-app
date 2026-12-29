pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker{
                    image node:18-alpine
                }
            }
            steps {
               sh '''
               npm --version
               npm ci
               '''
            }
        }
        stage('Test'){
            agent{
                docker{
                    image 'node:18-alpine'
                }
            }
            steps{
                sh '''
                npm test
                '''
            }
        }
    }
}
