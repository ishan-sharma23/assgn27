pipeline {
  agent any
  options { timestamps() }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Run in Docker') {
      steps {
        script {
          if (isUnix()) {
            sh 'docker compose up -d --build'
            sh 'docker compose ps'
          } else {
            bat 'docker compose up -d --build'
            bat 'docker compose ps'
          }
        }
      }
    }
  }
  post {
    always {
      archiveArtifacts artifacts: 'client/build/**', allowEmptyArchive: true
    }
  }
}
