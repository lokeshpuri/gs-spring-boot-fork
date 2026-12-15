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
                         curl -sS -u "$SONAR_AUTH_TOKEN:" "$SONAR_HOST_URL/api/authentication/validate"
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
-Dsonar.projectKey=SpringBoot-Project \
-Dsonar.projectName=SpringBoot-Project \
-Dsonar.token=$SONAR_AUTH_TOKEN
                        '''
                    }
                }
            }
        }
    }

}