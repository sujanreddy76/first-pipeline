pipeline{
    agent any
    stages{
        stage('Build'){
            steps{
                echo 'Build the application, sujan done some change'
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
