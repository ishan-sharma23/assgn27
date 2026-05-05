pipeline {
  agent any
  options { timestamps() }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Install and Build') {
      steps {
        script {
          dir('client') {
            if (isUnix()) {
              sh 'npm install'
              sh 'npm run build'
            } else {
              bat 'npm install'
              bat 'npm run build'
            }
          }
          dir('server') {
            if (isUnix()) {
              sh 'npm install'
            } else {
              bat 'npm install'
            }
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
