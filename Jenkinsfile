pipeline{
    agent any
    stages{
        stage ('checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Galaba-Haritha/ProjectCalci.git'
            }
        }
        stage ('build') {
            steps {
                dir ('web-calculator-main'){
                    sh 'mvn package'
                }
            }
        }
        
    }
}
