pipeline {
  agent any
  stages {
    stage('Checkout Code') {
      steps {
        git(branch: 'feature/made-some-pipeline-change', url: 'https://github.com/meganathanyuvaraj037-png/emc-nodejs-app.git', credentialsId: 'github-token')
      }
    }

    stage('Build Docker Image') {
      steps {
        bat 'docker build -t %IMAGE_NAME% .'
      }
    }

    stage('Show Docker Images') {
      steps {
        bat 'docker images'
      }
    }

  }
  environment {
    IMAGE_NAME = 'emc-nodejs-app:latest'
  }
}