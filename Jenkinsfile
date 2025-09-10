pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Pulls your code from GitHub
                git branch: 'main', url: 'https://github.com/sparshthoria/calculator.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building the Calculator Project..."
                // Example: list files in workspace
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests (you can add real tests later)..."
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploy step placeholder (optional for HTML/JS projects)."
            }
        }
    }
}
