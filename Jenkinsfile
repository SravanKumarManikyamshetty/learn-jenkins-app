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
               cleanWs()
               sh '''
               ls -la
               node --version
               npm --version
               npm ci --cache .npm
               npm run build
               ls -la
               cd build 
               pwd
               '''
            }
        }
        stage('Test'){
            steps{
                sh '''
                    FILE="/Users/sravan/.jenkins/workspace/first_build@2/build/index.html"
                    if [ -f "$FILE" ]; then
                      echo "yes"
                    else
                      echo "no"
                    fi
                '''
            }
        }
    }
}
