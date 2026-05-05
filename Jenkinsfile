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
          sh 'npm ci'
          sh 'npm run build || true'
        }
      }
    }
    stage('Test Server') {
      steps {
        dir('server') {
          sh 'npm ci'
          sh 'npm test'
        }
      }
    }
    stage('Build Docker Image') {
      steps {
        script {
          def tag = env.BRANCH_NAME ?: 'latest'
          sh "docker build -t ${env.REGISTRY}/${env.IMAGE}:${tag} ."
        }
      }
    }
    stage('Push Image') {
      when { expression { return env.DOCKERHUB_CREDENTIALS != null } }
      steps {
        withCredentials([usernamePassword(credentialsId: 'DOCKERHUB_CREDENTIALS', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          script {
            def tag = env.BRANCH_NAME ?: 'latest'
            sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
            sh "docker push ${env.REGISTRY}/${env.IMAGE}:${tag}"
          }
        }
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker compose up -d --build'
      }
    }
  }
  post {
    always {
      archiveArtifacts artifacts: 'client/build/**', allowEmptyArchive: true
    }
  }
}
