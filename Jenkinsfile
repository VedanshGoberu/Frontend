pipeline {
    agent any

    environment {
        FRONTEND_IMAGE = "agrobazaar-frontend"
        PROJECT_DIR = "FrontendPipeline"
        GIT_REPO = "https://github.com/yugasaimanikanta0313/FrontendPipeline.git"
        BRANCH = "main"
        EC2_HOST = "65.0.125.139"
        EC2_USER = "ec2-user"
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {

        stage('Deploy on EC2') {
            steps {
                sshagent(['ec2-ssh-key']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no $EC2_USER@$EC2_HOST << EOF
                        # Stop and remove old container
                        docker stop $FRONTEND_IMAGE || true
                        docker rm $FRONTEND_IMAGE || true

                        # Remove old image
                        docker rmi $FRONTEND_IMAGE || true

                        # Delete old project folder
                        sudo rm -rf $PROJECT_DIR

                        # Clone repo and build Docker image
                        git clone -b $BRANCH $GIT_REPO
                        cd $PROJECT_DIR
                        docker build -t $FRONTEND_IMAGE .

                        # Deploy container on port 3000
                        docker run -d -p 3000:3000 --name $FRONTEND_IMAGE $FRONTEND_IMAGE
                        EOF
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Frontend redeployed successfully on EC2 at port 3000!"
        }
        failure {
            echo "Deployment failed!"
        }
    }
}
