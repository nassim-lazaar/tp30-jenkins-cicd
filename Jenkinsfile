pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {
        stage('Git Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/nassim-lazaar/tp30-jenkins-cicd.git'
            }
        }

        stage('Build') {
            steps {
                dir('POV-JAVA') {
                    bat 'mvn clean install'
                }
            }
        }

        stage('Create Docker Image') {
            steps {
                dir('POV-JAVA') {
                    bat 'docker build -t lachgar/pos .'
                }
            }
        }

        stage('Run') {
            steps {
                bat 'docker rm -f test-pos 2>nul || exit /b 0'
                bat 'docker run --name test-pos -d -p 8585:8282 lachgar/pos'
            }
        }
    }
}
