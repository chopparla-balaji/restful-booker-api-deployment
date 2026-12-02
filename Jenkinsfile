pipeline {
    agent {
        label 'windows'
    }
    parameters {
        string(name:'BASE_URL', defaultValue:'https://restful-booker.herokuapp.com')
        string(name:'USERNAME', defaultValue:'admin')
        string(name:'PASSWORD', defaultValue:'password123')
    }
    stages {
        stage('Connect Git Hub Repo') {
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
        stage('Execute restful Automation Test Scripts') {
            steps {
                dir('restful') {
                    withEnv([
                        "BASE_URL=${params.BASE_URL}",
                        "USERNAME=${params.USERNAME}",
                        "PASSWORD=${params.PASSWORD}"
                    ]) {
                        bat 'pytest -v -s tests/test_create_bookings.py'
                        bat 'pytest -v -s tests/test_get_bookings.py'
                        bat 'pytest -v -s tests/test_partial_update_bookings.py'
                        bat 'pytest -v -s tests/test_update_bookings.py'
                        bat 'pytest -v -s tests/test_delete_bookings.py'
                    }
                }
            }
        }
    }
}