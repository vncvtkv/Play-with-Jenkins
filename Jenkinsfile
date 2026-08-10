pipeline {
    agent any // Choose Jenkins agent, on which built will be done, we need any
    
     environment {
        CHAT_ID = credentials('tg_id')
        BOT_TOKEN = credentials('bot_id')
    }

    triggers {
        pollSCM('H/5 * * * *') // We will launch it automatically via cron approximately once every 5 minutes.
    }

    tools {
        maven 'maven-3.8.1' // To build back we need Maven
        jdk 'jdk16' // and Java Developer Kit with right version
        nodejs 'node-16' // and NodeJS for frontend
    }

    stages {


        stage('Checkout') {
            steps {
            git url: 'https://github.com/vncvtkv/Play-with-Git-and-Gitea.git',
            branch: 'main',
            credentialsId: 'jenkins-gihub'
            }
        }


        stage('Build & Test backend') {
            steps {
                dir("sausage-store/backend") { // Move to backend dir
                    sh 'mvn package' // Build service with maven
                }
            }

            post {
                success {
                    junit 'sausage-store/backend/target/surefire-reports/**/*.xml' // We will transfer the test results to Jenkins.
                }
            }
        }

        stage('Build frontend') {
            steps {
                dir("sausage-store/frontend") {
                    sh 'npm install' // First, load all dependencies
                    sh 'npm run build' // run build
                }
            }
        }
        
        stage('Save artifacts') {
            steps {
                archiveArtifacts(artifacts: 'sausage-store/backend/target/sausage-store-0.0.1-SNAPSHOT.jar')
                archiveArtifacts(artifacts: 'sausage-store/frontend/dist/frontend/*')
            }
            post{
                success
                {
                        sh """curl -X POST -H 'Content-type: application/json' \\
                    --data '{"chat_id": "$CHAT_ID", "text": "<Укажите здесь своё имя и фамилию> собрал приложение." }' \\
                    https://api.telegram.org/bot$BOT_TOKEN/sendMessage"""
                }
            }
        }
    }
}
