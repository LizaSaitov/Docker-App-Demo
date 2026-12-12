pipeline {
    agent {
        kubernetes {
            yaml """
        apiVersion: v1
        kind: Pod
        spec:
          containers:
          - name: jnlp
            image: jenkins/inbound-agent
          - name: docker
            image: docker:27-dind
            securityContext:
              privileged: true
            args: ["--storage-driver=vfs"]
            env:
            - name: DOCKER_TLS_CERTDIR
              value: ""
          - name: helm
            image: alpine/helm:3.14.4
            command: ["cat"]
            tty: true
        """
        }
    }

    parameters {
        string(name: 'APP_PARM', defaultValue: 'docker-app-demo', description: 'Application Name')
        string(name: 'APP_DEPARTMENT', defaultValue: 'hr', description: 'Department Name')
    }

    environment {
        APP_NAME = "${params.APP_PARM}"
        DOCKERHUB_USER = 'lizaaliza'
        DEPARTMENT = "${params.APP_DEPARTMENT}"
    }


    stages {
        stage('Checkout') {
            steps {
		checkout scm
	    }
	}
	
        stage('Build') {
            steps {
                container('docker'){
                    echo 'Building Docker Image...'
                    sh '''
                        for i in $(seq 1 3); do docker info >/dev/null 2>&1 && exit 0; sleep 2; done
                        echo "docker daemon did not start"; docker info; exit 1
                    '''
                    sh "docker build -t ${env.DOCKERHUB_USER}/${env.APP_NAME}:${env.BUILD_NUMBER} -t ${env.DOCKERHUB_USER}/${env.APP_NAME}:latest ."
                }
            }
        }

        stage('Security Scan') {
            steps {
                container('docker'){
                    sh "docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.56.2 image --ignore-unfixed --severity HIGH,CRITICAL --exit-code 0 ${env.DOCKERHUB_USER}/${env.APP_NAME}:${env.BUILD_NUMBER}"
                }
            }
        }


        stage('Test') {
            steps {
                container('docker'){
                    sh '''
                        docker run -d --name smoke-${BUILD_NUMBER} ${DOCKERHUB_USER}/${APP_NAME}:${BUILD_NUMBER}
                        sleep 5
                        docker exec smoke-${BUILD_NUMBER} python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8080/').read())"
                        docker rm -f smoke-${BUILD_NUMBER}
                    '''
                }
            }
        }


        stage('Deploy') {
            steps {
                container('docker'){
                    echo 'Deploying to Docker Hub...'
                    withCredentials([usernamePassword(credentialsId: 'liza-dockerhub', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        sh '''
                            echo "$PASS" | docker login -u "$USER" --password-stdin
                            docker push ${DOCKERHUB_USER}/${APP_NAME}:${BUILD_NUMBER}
                            docker push ${DOCKERHUB_USER}/${APP_NAME}:latest
                        '''
                    }
                }
            }
        }
    stage('Update & Push GitOps') {
        steps {
            container('helm') {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-credentials', 
                        usernameVariable: 'GIT_USER', 
                        passwordVariable: 'GIT_TOKEN' )]) 
                        {
                    sh '''
                        rm -rf gitops
                        git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/LizaSaitov/GitOps-Project.git gitops
                        mkdir -p gitops/systems/${DEPARTMENT}/qa
                        # one file per app: systems/<department>/<env>/${APP_NAME}.yaml
                        helm template ${APP_NAME} ./helmchart \
                          --set pods.image=${DOCKERHUB_USER}/${APP_NAME} \
                          --set pods.tag=${BUILD_NUMBER} \
                          > gitops/systems/${DEPARTMENT}/qa/${APP_NAME}.yaml
                        cd gitops
                        git config user.name "Jenkins User"
                        git config user.email "jenkins@user.com"
                        git add systems/${DEPARTMENT}/qa/${APP_NAME}.yaml
                        git commit -m "Update ${APP_NAME} to ${BUILD_NUMBER} [skip ci]" || echo "No changes"
                        git push origin main
                    '''
                }
            }
        }
    }
    }
    post {
        success {
            slackSend(channel: '#devops-project', color: 'good',
                message: "${env.APP_NAME} build #${env.BUILD_NUMBER} succeeded: ${env.BUILD_URL}")
        }
        failure {
            slackSend(channel: '#devops-project', color: 'danger',
                message: "${env.APP_NAME} build #${env.BUILD_NUMBER} failed: ${env.BUILD_URL}")
        }
    }

}
