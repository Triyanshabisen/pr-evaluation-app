pipeline {
    agent any

    stages {
        stage('Checkout Application') {
            steps {
                echo 'Fetching application source code'
                checkout scm
            }
        }

        stage('Checkout Evaluation Script') {
            steps {
                dir('evaluation-scripts') {
                    git branch: 'main',
                        url: 'https://github.com/Triyanshabisen/pr-evaluation-scripts.git'
                }
            }
        }

        stage('Run Evaluation') {
            steps {
               bat '"C:\\Users\\91898\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" evaluation-scripts/evaluate.py .'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'evaluation-scripts/evaluation_report.txt',
                             allowEmptyArchive: true
        }
    }
}