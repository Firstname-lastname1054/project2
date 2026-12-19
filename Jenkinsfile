pipeline{
	agent any
	stages{
		stage("Fetch code"){
			steps{
				git branch: 'main',url:'https://github.com/Firstname-lastname1054/project2.git'
			}
		}
                stage("Build Docker Image"){
                        steps{
				sh 'docker build -t firstnamelastname4435/project2:${BUILD_NUMBER}'
                        }
                }
                stage("Login to Docker Hub"){
                        steps{
				script {
					withCredentials([usernamePassword(credentialsId: 'docker-cred', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
					sh "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin "
					}
				} 
                        }
                }
                stage("Push Image to Docker"){
                        steps{
				sh 'docker push firstnamelastname4435/project2:${BUILD_NUMBER}'
                        }	
                }
		stage("Update image to minikube"){
                        steps{
                                sh 'kubectl set image deoplyment proj2 project2=firstnamelastname4435/project2:${BUILD_NUMBER}'
                        }
                }

	}
}
