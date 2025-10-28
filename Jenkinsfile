pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM',
                  branches: [[name: '*/main']],  // or your default branch
                  userRemoteConfigs: [[
                      url: 'https://github.com/juhimehta2529/simple_webapp.git',
                      credentialsId: '' // replace with your PAT credential ID
                  ]]
                ])
            }
        }

        stage('Show Workspace') {
            steps {
                echo 'Showing current workspace directory...'
                bat 'cd'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building Docker images for webapp and dbapp...'
                bat 'docker-compose build'
            }
        }

        // stage('Run Tests') {
        //     steps {
        //         echo 'Running tests (if available)...'
        //         bat 'docker run --rm webapp_image pytest || echo "No tests found"'
        //     }
        // }

        stage('Deploy Containers') {
            steps {
                echo 'Starting services using Docker Compose...'
                bat 'docker-compose up -d'
            }
        }

        stage('Verify Running Containers') {
            steps {
                echo 'Listing running containers...'
                bat 'docker ps'
            }
        }
    }

    post {
        always {
            echo 'Cleaning up containers after pipeline completion...'
            bat 'docker-compose down'
        }
    }
}
