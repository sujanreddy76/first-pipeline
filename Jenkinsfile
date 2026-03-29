pipeline{
    agent any
    stages{
        stage('Build'){
            steps{
                echo 'Build the application'
            }
        }
        stage('Sonar'){
            steps{
                echo 'Executing Sonar'
            }
        }
        stage('DockerBuild'){
            steps{
                echo 'Building Docker Image'
            }
        }
    }
}
