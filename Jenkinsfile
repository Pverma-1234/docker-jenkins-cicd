pipeline{
    agent any

    stages{
        stage('Checkout'){
            steps{
                echo 'Pulling code from Github'
                checkout scm
            }
        }
        stage('Build Image'){
            steps{
                echo 'Building Docker image'
                sh 'docker build -t jenkins-cicd:${BUILD_NUMBER} .'
            }
        }
        stage('Deploy Container'){
            steps{
                echo 'Deploying Application'
                sh '''
                    docker stop jenkins-demo || true
                    docker rm jenkins-demo || true

                    docker run -d \
                    --name jenkins-demo \
                    -p 8084:80 \
                    jenkins-cicd:${BUILD_NUMBER} .

                    '''
            }
        }
    }
}