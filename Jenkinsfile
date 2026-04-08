pipeline {
    agent any
    environment {
        FIREBASE_TOKEN = credentials('firebase-token')
    }
    stages {
        stage('Build') {
            steps {
                echo 'Installing dependencies and preparing build...'
                // Como instalamos manualmente no container antes, apenas listamos os arquivos
                sh 'ls -la'
            }
        }
        stage('Testing') {
            steps {
                echo 'Deploying to Testing environment...'
                sh "firebase hosting:channel:deploy testing --token ${FIREBASE_TOKEN} --non-interactive"
            }
        }
        stage('Staging') {
            steps {
                echo 'Deploying to Staging environment...'
                sh "firebase hosting:channel:deploy staging --token ${FIREBASE_TOKEN} --non-interactive"
            }
        }
        stage('Production') {
            steps {
                echo 'Deploying to Production environment...'
                sh "firebase deploy --only hosting --token ${FIREBASE_TOKEN} --non-interactive"
            }
        }
    }
}