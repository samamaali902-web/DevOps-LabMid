pipeline {
    agent {
        label 'fa23-bai-024-linux'
    }

    options {
        timestamps()
    }

    environment {
        REPORT_URL = 'http://host.docker.internal:5001/report'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Job Name: $JOB_NAME"
                    echo "Build Number: $BUILD_NUMBER"
                    echo "Agent Name: $NODE_NAME"
                    echo "Workspace: $WORKSPACE"
                    python3 --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m pip install --break-system-packages -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    set +e
                    python3 -m pytest tests/ -v --json-report --json-report-file=pytest-report.json
                    TEST_EXIT=$?
                    echo $TEST_EXIT > test-exit-code.txt
                    exit 0
                '''
            }
        }

        stage('Generate Report') {
            steps {
                withCredentials([string(credentialsId: 'report-token', variable: 'REPORT_TOKEN')]) {
                    sh 'python3 scripts/send_report.py'
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'pytest-report.json,test-exit-code.txt', allowEmptyArchive: true
            }
        }

        stage('Check Test Result') {
            steps {
                script {
                    def testExit = readFile('test-exit-code.txt').trim()
                    if (testExit != '0') {
                        error('Automated tests failed. Check archived test report.')
                    }
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline completed with status: ${currentBuild.currentResult}"
        }
    }
}


