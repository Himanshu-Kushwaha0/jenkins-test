pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: myjenkins
  containers:
  - name: kubectl
    image: alpine/k8s:1.28.3
    command:
    - cat
    tty: true
'''
        }
    }
    
    stages {
        stage('Hello from Git') {
            steps {
                echo '🎉 Jenkins successfully pulled code from GitHub!'
                echo "Repository: ${env.GIT_URL}"
                echo "Branch: ${env.GIT_BRANCH}"
            }
        }
        
        stage('Check Files') {
            steps {
                sh 'ls -la'
                sh 'pwd'
                echo '✅ Repository contents listed'
            }
        }
        
        stage('Check Kubernetes') {
            steps {
                container('kubectl') {
                    sh 'kubectl get pods -n bookinfo'
                    echo '✅ Connected to Kubernetes cluster'
                }
            }
        }
    }
    
    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
    }
}
