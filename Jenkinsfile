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
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
                doc         -Dsonar.projectkey=SpringBoot-Project \
                         Dsonar-.projectName=SpringBoot-Project
                        '''
                    }
                }
            }
        }
    }

}