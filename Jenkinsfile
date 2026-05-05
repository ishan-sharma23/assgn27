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
    stage('Run Server') {
      steps {
        dir('server') {
          script {
            if (isUnix()) {
              sh 'node -e "require(\'./server\'); setTimeout(function(){ process.exit(0); }, 5000)"'
            } else {
              bat 'node -e "require(\'./server\'); setTimeout(function(){ process.exit(0); }, 5000)"'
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
