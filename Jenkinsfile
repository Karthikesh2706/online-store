pipeline {
    agent any
    stages {
        stage('Pull Code') {
            steps {
                git 'https://github.com/<your-username>/online-store.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t online-store:latest .'
            }
        }
        stage('Blue-Green Deploy') {
            steps {
                script {
                    def blue = sh(script: "docker ps -q -f name=blue", returnStatus: true) == 0
                    def green = sh(script: "docker ps -q -f name=green", returnStatus: true) == 0

                    if (blue) {
                        sh '''
                            docker stop blue && docker rm blue
                            docker run -d --name=green -p 80:80 online-store:latest
                        '''
                    } else {
                        sh '''
                            docker stop green && docker rm green
                            docker run -d --name=blue -p 80:80 online-store:latest
                        '''
                    }
                }
            }
        }
    }
}
