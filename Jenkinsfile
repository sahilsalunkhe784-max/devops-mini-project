pipeline {
  agent any

  environment {
    IMAGE = "sahilsalunkhe_12/devops-mini:latest"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout([$class: 'GitSCM',
          branches: [[name: '*/main']],
          userRemoteConfigs: [[url: 'https://github.com/sahilsalunkhe784-max/devops-mini-project.git']]
        ])
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t $IMAGE .'
      }
    }

    stage('Run Container (temp)') {
      steps {
        // stop any old container on 3000 if needed
        sh '''
          CID=$(docker ps -q --filter "ancestor=$IMAGE") || true
          [ -n "$CID" ] && docker rm -f $CID || true
          docker run -d --name devops-mini -p 3000:3000 $IMAGE
        '''
      }
    }
  }

  post {
    always {
      sh 'docker ps'
    }
  }
}
