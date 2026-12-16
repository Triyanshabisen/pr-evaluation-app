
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

        stage('Auto Merge Pull Request') {
            when {
                changeRequest()
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'github-jenkins',
                    usernameVariable: 'GITHUB_USER',
                    passwordVariable: 'GITHUB_TOKEN'
                )]) {
                    powershell '''
                        $headers = @{
                            Authorization = "Bearer $env:GITHUB_TOKEN"
                            Accept = "application/vnd.github+json"
                            "X-GitHub-Api-Version" = "2022-11-28"
                            "User-Agent" = "Jenkins-PR-Evaluation"
                        }

                        $body = @{
                            merge_method = "squash"
                        } | ConvertTo-Json

                        $uri = "https://api.github.com/repos/Triyanshabisen/pr-evaluation-app/pulls/$env:CHANGE_ID/merge"

                        $response = Invoke-RestMethod -Method Put `
                            -Uri $uri `
                            -Headers $headers `
                            -ContentType "application/json" `
                            -Body $body

                        Write-Host "Pull request merged successfully!"
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'evaluation_report.txt',
                             allowEmptyArchive: true
        }
    }
}
