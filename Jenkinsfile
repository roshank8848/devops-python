pipeline {
    agent any

    environment {
        // Define a default version if git describe fails
        APP_VERSION = "0.0.${BUILD_NUMBER}"
    }

    stages {
        stage('Init') {
            steps {
                script {
                    // Try to get version from git tag
                    try {
                        // Ensure tags are fetched
                        sh 'git fetch --tags'
                        
                        // Get the version from git describe
                        def gitVersion = sh(script: "git describe --tags --always", returnStdout: true).trim()
                        
                        if (gitVersion) {
                            env.APP_VERSION = gitVersion
                        }
                    } catch (Exception e) {
                        echo "Could not get version from git, using default: ${env.APP_VERSION}"
                    }
                }
                echo "Building version: ${env.APP_VERSION}"
            }
        }

        stage('Build') {
            steps {
                echo "Installing dependencies..."
                sh 'pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // --cov=app creates a coverage report
                sh 'pytest --junitxml=test-results.xml'
            }
            post {
                always {
                    junit 'test-results.xml'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying version ${env.APP_VERSION}..."
                
                // MOCK DEPLOYMENT STEPS
                // In a real scenario, you might use SCP, Ansible, or simple shell commands via SSH
                
                // 1. Copy service file (would need sudo or root access)
                echo "cp calculator.service /etc/systemd/system/calculator.service"
                
                // 2. Copy nginx config
                echo "cp nginx.conf /etc/nginx/sites-available/calculator"
                echo "ln -s /etc/nginx/sites-available/calculator /etc/nginx/sites-enabled/"
                
                // 3. Reload systemd and restart service
                echo "systemctl daemon-reload"
                echo "systemctl enable calculator"
                echo "systemctl restart calculator"
                
                // 4. Restart Nginx
                echo "systemctl restart nginx"
            }
        }
    }
}
