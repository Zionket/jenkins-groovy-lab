
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking application files'

                sh '''
                    test -f index.html
                    test -f style.css
                    test -f script.js
                '''

                echo 'All application files are available'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing JavaScript syntax'

                sh 'node --check script.js'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging login application'

                sh 'zip -r login-app.zip index.html style.css script.js'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'login-app.zip',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Login application pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check the console output.'
        }
    }
}
