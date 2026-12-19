pipeline {
    agent any
    environment {
        DOTNET_CLI_Home ="C:\\Program Files\\dotnet"
    }
    stages{
        stage("Checkout") {
            steps {
               checkout scm
            }

        }
        stage("Restore") {
            steps{
                bat "dotnet restore"
            }

        }
        stage("Build") {
            steps{
                bat "dotnet build --configuration Release"
            }

        }
        stage("Test") {
            steps{
                bat "dotnet test --no-restore --configuration Release"
            }

        }
        stage("Publish") {
            step{
                bat "dotnet publish --no-restore --configuration .\\publish"
            }
        }
    }
        post {
            success{
                echo "build,test and publish stages successfully"
            }
        }
    }
