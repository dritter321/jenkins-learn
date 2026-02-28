pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  parameters {
    choice(name: 'ENV', choices: ['dev', 'test'], description: 'Target environment')
    booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run tests stage?')
  }

  stages {
    stage('Checkout (optional)') {
      steps {
        echo "No SCM configured yet. Next step: connect a Git repo. (WORKING ON IT)"
      }
    }

    stage('Build') {
      steps {
        sh 'echo "Building for ENV=${ENV}"'
        sh 'uname -a'
      }
    }

    stage('Test') {
      when { expression { return params.RUN_TESTS } }
      steps {
        sh 'echo "Running tests..."'
        sh 'sleep 2'
      }
    }

    stage('Archive artifact') {
      steps {
        sh 'mkdir -p out && date > out/build-info.txt'
        archiveArtifacts artifacts: 'out/**', fingerprint: true
      }
    }
  }

  post {
    always {
      echo "Build finished with status: ${currentBuild.currentResult}"
    }
  }
}
