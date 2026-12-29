pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
               sh '''
               ls -la
               node --version
               npm --version
               npm ci --cache .npm
               npm run build
               '''
            }
        }
        stage('Test'){
            agent {
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps{
                sh '''
                    FILE="/Users/sravan/.jenkins/workspace/first_build/build/index.html"
                    if [ -f "$FILE" ]; then
                      echo "yes"
                    else
                      echo "no"
                    fi
                    npm test
                '''
            }
        }
    }
}
