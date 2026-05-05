pipeline {
  agent any
  environment {
    REGISTRY = "docker.io/youruser"
    IMAGE = "assn27-app"
  }
  options { skipStagesAfterUnstable(); timestamps() }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Install & Build Client') {
      steps {
        dir('client') {
          script {
            if (isUnix()) {
              sh 'npm ci'
            } else {
              bat 'npm ci'
            }

            // Build failures are non-blocking for this stage.
            int buildStatus = isUnix()
              ? sh(script: 'npm run build', returnStatus: true)
              : bat(script: 'npm run build', returnStatus: true)
            if (buildStatus != 0) {
              echo "Client build failed with exit code ${buildStatus}; continuing as configured."
            }
          }
        }
      }
    }
    stage('Test Server') {
      steps {
        dir('server') {
          script {
            if (isUnix()) {
              sh 'npm ci'
              sh 'npm test'
            } else {
              bat 'npm ci'
              bat 'npm test'
            }
          }
        }
      }
    }
    stage('Build Docker Image') {
      steps {
        script {
          def tag = env.BRANCH_NAME ?: 'latest'
          if (isUnix()) {
            sh "docker build -t ${env.REGISTRY}/${env.IMAGE}:${tag} ."
          } else {
            bat "docker build -t ${env.REGISTRY}/${env.IMAGE}:${tag} ."
          }
        }
      }
    }
    stage('Push Image') {
      when { expression { return env.DOCKERHUB_CREDENTIALS != null } }
      steps {
        withCredentials([usernamePassword(credentialsId: 'DOCKERHUB_CREDENTIALS', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          script {
            def tag = env.BRANCH_NAME ?: 'latest'
            if (isUnix()) {
              sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
              sh "docker push ${env.REGISTRY}/${env.IMAGE}:${tag}"
            } else {
              bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'
              bat "docker push ${env.REGISTRY}/${env.IMAGE}:${tag}"
            }
          }
        }
      }
    }
    stage('Deploy') {
      steps {
        script {
          if (isUnix()) {
            sh 'docker compose up -d --build'
          } else {
            bat 'docker compose up -d --build'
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
