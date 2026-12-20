pipeline {
    agent any
    environment {
        DOTNET_CLI_HOME = 'C:\\Jenkins\\dotnet-home'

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
            steps{
                bat "dotnet publish --no-restore --configuration .\\publish"
            }
        }
        stage("Deployment") {
            steps {
                bat '''
                    if exist "C:\\inetpub\\wwwroot\\PublishdotnetAppln" rmdir /q /s "C:\\inetpub\\wwwroot\\PublishdotnetAppln"
                    mkdir "C:\\inetpub\\wwwroot\\PublishdotnetAppln"
                '''
                bat "C:\\Windows\\System32\\xcopy.exe /E /Y /I publish\\* C:\\inetpub\\wwwroot\\PublishdotnetAppln"
            }
          
        }
    }
    post {
        success {
            echo "build,test and publish stages successfully"
            }
        }
    }
