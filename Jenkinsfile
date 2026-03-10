pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        sh 'whoami'
        sh 'pwd'
        sh 'ls -la'
        sh 'echo "Hello from repo pipeline"'
      }
    }

    stage('Debug') {
      steps {
        sh 'echo "Build number: $BUILD_NUMBER"'
        sh 'echo "Job name: $JOB_NAME"'
        sh 'echo "Workspace: $WORKSPACE"'
      }
    }
  }
}
