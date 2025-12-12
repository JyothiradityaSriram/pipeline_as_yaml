pipeline {
  agent any

  environment {
    // === Basic settings ===
    BUILD_TYPE        = "${BUILD_TYPE ?: 'npm'}"                  // npm | rust | kaniko
    APP_NAME          = "${APP_NAME ?: 'project-frontend'}"
    REGISTRY          = "${REGISTRY ?: 'registry.example.com'}"
    NPM_REGISTRY_URL  = "${NPM_REGISTRY_URL ?: 'https://npm.xxx.sx.xxx:8081/nexus/repository/npm-group/'}"
    // IMAGE_TAG and IMAGE are computed at runtime
  }

  options {
    buildDiscarder(logRotator(numToKeepStr: '30'))
    timestamps()
    ansiColor('xterm')
  }

  stages {

    /* ------------------------ CHECKOUT ------------------------ */

    stage('Checkout') {
      steps {
        checkout scm
        script {
          echo "Build type: ${env.BUILD_TYPE}"
          echo "App name: ${env.APP_NAME}"
        }
      }
    }

    /* ------------------------ PREPARE ENV ------------------------ */

    stage('Prepare Environment') {
      steps {
        script {
          // Build numbers only available at runtime
          env.IMAGE_TAG = env.IMAGE_TAG ?: "1.0.${env.BUILD_NUMBER ?: 'SNAP'}"
          env.IMAGE     = "${env.REGISTRY}/${env.APP_NAME}:${env.IMAGE_TAG}"

          echo "Computed IMAGE_TAG: ${env.IMAGE_TAG}"
          echo "Docker IMAGE: ${env.IMAGE}"
        }
      }
    }

    /* ------------------------ BUILD APPLICATION ------------------------ */

    stage('Build Application') {
      when {
        anyOf {
          environment name: 'BUILD_TYPE', value: 'npm'
          environment name: 'BUILD_TYPE', value: 'rust'
        }
      }
      steps {
        script {
          if (env.BUILD_TYPE == 'npm') {
            echo "=== NPM BUILD SELECTED ==="
            sh """
              echo 'Cleaning npm cache'
              npm cache clean --force || true

              echo 'Setting npm registry'
              npm set registry ${NPM_REGISTRY_URL}

              echo 'Installing dependencies'
              npm install

              echo 'Running tests (non-fatal)'
              npm run test || true
            """
          }

          if (env.BUILD_TYPE == 'rust') {
            echo "=== RUST BUILD SELECTED ==="
            sh """
              cargo clean || true
              cargo build --release
            """
          }
        }
      }
    }

    /* ------------------------ KANIKO IMAGE BUILD ------------------------ */

    stage('Build Docker Image (Kaniko)') {
      when {
        environment name: 'BUILD_TYPE', value: 'kaniko'
      }
      steps {
        script {
          echo "=== BUILD TYPE: KANIKO ==="
          echo "Building Docker image using Kaniko"
        }

        container('kaniko') {
          withCredentials([
            usernamePassword(
              credentialsId: 'REGISTRY_CREDS',
              usernameVariable: 'REG_USER',
              passwordVariable: 'REG_PASS'
            )
          ]) {

            sh """
              echo 'Creating Docker config for Kaniko'

              mkdir -p /kaniko/.docker
              cat <<EOF >/kaniko/.docker/config.json
              {
                "auths": {
                  "${REGISTRY}": {
                    "username": "${REG_USER}",
                    "password": "${REG_PASS}"
                  }
                }
              }
EOF

              echo 'Starting Kaniko build...'

              /kaniko/executor \
                --dockerfile=Dockerfile \
                --context=${WORKSPACE} \
                --destination=${IMAGE} \
                --cache=true \
                --verbosity=info
            """
          }
        }
      }
    }

    /* ------------------------ OPTIONAL: ADD DEPLOY STAGE BELOW ------------------------ */

  }

  /* ------------------------ POST BUILD ------------------------ */

  post {
    always {
      script {
        echo "Post-build: collecting artifacts / reports"
        // Example:
        // junit allowEmptyResults: true, testResults: 'reports/**/*.xml'
        // archiveArtifacts artifacts: 'dist/**', fingerprint: true
      }
    }

    success {
      echo "BUILD SUCCESS: ${env.BUILD_URL}"
    }

    failure {
      echo "BUILD FAILED: ${env.BUILD_URL}"
    }
  }
}
