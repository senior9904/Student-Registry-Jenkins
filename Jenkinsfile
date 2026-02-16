pipeline {
    
    agent any

    stages {
        stage('Checkout the repository') {
            steps{
               git branch: 'master',
               url: 'https://github.com/senior9904/Student-Registry-Jenkins.git'          
            }        
        }
        stage('Install dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Start application') {
            steps {
                bat 'node index.js'
            }
        }

        stage('Run tests') {
            steps {
                bat 'npm test'
            }
        }
       
    }
   
}
