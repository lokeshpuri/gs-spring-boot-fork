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
                        if [ -n "$SONAR_AUTH_TOKEN" ]; then
    echo "TOKEN_PRESENT"
else
    echo "TOKEN_MISSING"
fi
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

        stage('Quality Gate'){
            steps{
                timeout(time: 5, unit: 'MINUTES'){
                    waitForQualityGate abortPipeline:true
                }
            }
        }

        stage('Archeive Artifact'){
            steps{
                archiveArtifacts artifacts: 'initial/target/*.jar', fingerprint:true
            }
        }

        stage('Docker Build'){
            steps{
                dir('initial'){
                sh 'docker build -t springboot-app .'
                }
            }
        }

        stage('Deployment'){
            steps{
                sh '''
                 docker rm -f springboot-container || true
                 docker run -d --name springboot-container -p 8081:8080 springboot-app
                 '''
            }
        }
    }

}