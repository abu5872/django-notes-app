pipeline {
    agent any

    environment {
        APP_PORT = "8000"
        APP_HOST = "0.0.0.0"
    }

    stages {
        stage('Clone Repo') {
            steps {
                echo 'GitHub se code la rahe hain...'
                git branch: 'main', url: 'https://github.com/abu5872/django-notes-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Python dependencies install kar rahe hain...'
                sh '''
                    python3 -m venv venv
                    ./venv/bin/pip install --upgrade pip
                    ./venv/bin/pip install -r requirements.txt
                    ./venv/bin/pip install --upgrade setuptools
                    ./venv/bin/pip install --upgrade gunicorn
                    ./venv/bin/pip install mysqlclient
                '''
            }
        }

        stage('Run Application') {
            steps {
                echo 'Django app systemd se restart kar rahe hain...'
                sh '''
                    sudo systemctl restart django-notes
                    sleep 3
                    sudo systemctl status django-notes --no-pager
                '''
            }
        }
    }
}
