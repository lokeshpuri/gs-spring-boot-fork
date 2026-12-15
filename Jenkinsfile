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

        stage('Code Analysis'){
            steps{
                dir('initial'){
                    withSonarQubeEnv('sonar-server'){
                        sh '''
                        mvn sonar:sonar \
                doc         -Dsonar.projectkey=SpringBoot-Project \
                         Dsonar-.projectName=SpringBoot-Project
                        '''
                    }
                }
            }
        }
    }

}