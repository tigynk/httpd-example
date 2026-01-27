pipeline {
    agent any
 
    environment {
        IMAGE_NAME = "httpd-jenkins-demo"
        CONTAINER_NAME = "httpd-demo"

    }

    stages {
       
        stage('Checkout') {
           steps {
               echo 'Code checked from git'

           }
        }


        stage('Build docker image') {
           steps {
               sh 'docker build -t $IMAGE_NAME .'

           }

        }

        stage('Remove the old containder') {
            steps {
                sh 'docker rm -f $CONTAINER_NAME || TRUE'

            }

        }

        stage('Run Container') {
            steps {
                sh '''
                docker run -d --name $CONTAINER_NAME \
                -p 8085:80 \
                $IMAGE_NAME \
                '''
            }

        }

    } 

}
