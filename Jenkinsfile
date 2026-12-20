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
                bat '''
                dotnet publish --no-restore --configuration Release -o publish
                echo Checking published files...
                
                dir publish
                echo Listing all published files...
                dir /s /b publish
                '''
            }
        }
        stage("Deployment") {
            steps {
                bat '''
                if not exist "publish\\web.config" (
                echo ERROR: Publish output is missing!
                exit /b 1
            )

            if not exist "C:\\inetpub\\wwwroot\\PublishdotnetAppln\\publish" mkdir "C:\\inetpub\\wwwroot\\PublishdotnetAppln\\publish"

            xcopy /E /Y /I "publish\\*" "C:\\inetpub\\wwwroot\\PublishdotnetAppln\\publish\\"

            if errorlevel 1 exit /b 1
        '''
        }
    }

    }
    post {
        success {
            echo "build,test and publish stages successfully"
            }
        }
    }
