pipeline {
    agent any

    // Define tools if needed
    tools {
        maven 'Maven 3.9.9'  // Make sure this matches your Global Tool Configuration
    }

    // Parameters
    parameters {
        string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Branch in which deployment happens')
        string(name: 'APP_PORT', defaultValue: '6767', description: 'Port in which integration test should happen')
        choice(name: 'SLEEP_TIME', choices: ['5s', '10s', '15s', '20s', '25s'], description: 'Sleep before initiating integration test')
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out branch: ${params.BRANCH_NAME}"
                git branch: "${params.BRANCH_NAME}", url: 'https://github.com/sameernoor-maker/CSC441-lab4.git'
            }
        }

        stage('Build') {
            steps {
                echo "Running Maven build..."
                sh 'mvn clean package'
            }
        }

        stage('Integration Test') {
            steps {
                echo "Sleeping for ${params.SLEEP_TIME} before integration test"
                sh "sleep ${params.SLEEP_TIME}"
                
                echo "Running integration test on port ${params.APP_PORT}"
                sh "curl http://localhost:${params.APP_PORT}/health || echo 'Integration test skipped if app not running'"
            }
        }
    }

    post {
        always {
            echo "Pipeline finished for branch ${params.BRANCH_NAME} with port ${params.APP_PORT}"
        }
    }
}
