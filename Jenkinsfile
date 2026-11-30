pipeline{
    agent any
    stages{
        stage('Checkout'){
            steps{
                checkout scm
            }
        }
        stage ('Build'){
            steps{
                echo 'compiling java application'
                script {
                    if (isUnix()) {
                        sh 'javac App.java AppTest.java'
                    } else {
                        bat 'javac App.java AppTest.java'
                    }
                }
            }
        }
        stage('Test'){
            steps{
                echo 'Executing automated tests'
                script {
                    if (isUnix()) {
                        sh 'java -cp . AppTest'
                    } else {
                        bat 'java -cp . AppTest'
                    }
                }
            }
        }
        stage('Run Application'){
            steps{
                echo 'Running Java Application'
                script {
                    if (isUnix()) {
                        sh 'java -cp . App'
                    } else {
                        bat 'java -cp . App'
                    }
                }
            }
        }
    }
    post{
        success{
            echo 'CI pipeline completed successfully'
        }
        failure{
            echo 'CI pipeline failed'
        }
    }
}