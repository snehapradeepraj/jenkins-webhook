pipeline{
    agent any
        stages{
            stage('Checkout Source code'){
                steps{
                    echo 'Pulling Code from Github repo'
                    checkout scm
                }
            }

            stage('Build & Execute Script'){
                steps{
                    echo 'Running first.py ...'
                    sh '/usr/local/bin/python3 first.py'
                }
            }

            stage('Code Stability check'){
                steps{
                    echo 'Python Script executed successfully'
                }

            }
        }

        post{
            success{ echo 'Success : CI pipeline executed successfully' }
            failure{ echo 'Failure : CI pipeline failed' }
        }
    }

