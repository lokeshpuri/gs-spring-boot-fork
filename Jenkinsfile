pipeline{
    agent any

    tools{
        maven "Maven-3"
    }

    stages{
        stage('Build'){
            steps{
                dir('initial'){
                    sh 'mvn clean package'
                }
            }
        }
    }

}