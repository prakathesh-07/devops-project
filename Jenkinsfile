pipeline {
    agent any

    stages {

        stage('Build Docker') {
            steps {
                bat 'docker build -t team-site .'
            }
        }

        stage('Push Image') {
            steps {
                bat 'docker tag team-site mip5121/team-site:v1'
                bat 'docker push mip5121/team-site:v1'
            }
        }
    }
}