pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: 'https://github.com/Nevin-John/demo-gittttt.git',
                    branch: 'main',
                    credentialsId: 'git-private'
                )
            }
        }
    }
}
