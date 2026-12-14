pipeline {
    agent any
    environment {
        IMAGE = 'yurmayhem/dockerhub-demo'
    }
    stages {
        stage('Build Image') {
            steps {
                bat 'docker build -t %IMAGE%:%BUILD_NUMBER% -t %IMAGE%:latest .'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'cce-dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    bat '@echo %DH_TOKEN%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker push %IMAGE%:%BUILD_NUMBER%'
                    bat 'docker push %IMAGE%:latest'
                }
            }
        }
    }
    post {
        always {
            bat 'docker logout'
        }
    }
}