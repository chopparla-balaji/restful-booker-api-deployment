pipeline {
    agent {
        label 'windows'
    }
    parameters {
        string(name:'BASE_URL', defaultValue:'https://restful-booker.herokuapp.com')
        string(name:'TEST_USERNAME', defaultValue:'admin')
        string(name:'PASSWORD', defaultValue:'password123')
    }
    stages {
        stage('Connect GitHub Repository') {
            steps {
                dir('restful') {
                    git url: 'https://github.com/chopparla-balaji/restful-booker-api-automation',
                    branch: 'main'
                }
            }
        }
        stage('Install Packages') {
            steps {
                dir('restful') {
                    bat 'pip install -r requirements.txt'
                }
            }
        }
        stage('Execute Restful Automation Test Scripts') {
            steps {
                dir('restful') {
                    withEnv([
                        "BASE_URL=${params.BASE_URL}",
                        "TEST_USERNAME=${params.TEST_USERNAME}",
                        "PASSWORD=${params.PASSWORD}"
                    ]) {
                        bat 'pytest -v -s tests/'
                    }
                }
            }
        }
    }
}
