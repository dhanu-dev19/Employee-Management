pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        // Updated specific to this project
        APP_NAME = 'Employee-Management'
        BUILD_ENV = 'Development'
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Initializing automatic build for ${APP_NAME}..."
                checkout scm
            }
        }

        stage('Clean & Compile') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Unit Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package & Archive') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }

        stage('Deploy to Nexus') {
                            steps {
                                echo 'Pushing final compiled release artifact to Sonatype Nexus...'
                                // The "-s" flag explicitly forces Maven to use your authenticated settings file
                                bat 'mvn deploy -s "C:\\Users\\Dhanush\\.m2\\settings.xml" -DskipTests'
                            }
                      }
    }

    post {
        always {
            junit 'target/surefire-reports/*.xml'
            cleanWs()
        }
        success {
            echo "Successfully built and deployed ${APP_NAME} to production repository infrastructure!"
            archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true
        }
    }
}