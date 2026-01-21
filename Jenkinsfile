pipeline {
    agent any

    environment {
        IMAGE_NAME = "httpd-jenkins-demo"
        CONTAINER_NAME = "httpd_demo"

    }

    stages {
        
        stage('Checkout') {
            steps {
                echo "Code checked out from Git"

            }

        }


        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'

            }

        }

        stage('Remove Old Container') {
            steps {
                sh 'docker rm -f $CONTAINER_NAME || true'

            }

        }

        stage('Run Container') {
            steps {
                sh '''
                docker run -d \
                --name $CONTAINER_NAME \
                -p 8085:80 \
                $IMAGE_NAME 
                '''
            }
        }
    }
}

