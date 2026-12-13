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

        stage('Install System Dependencies') {
            steps {
                echo 'System dependencies install kar rahe hain...'
                sh '''
                    sudo apt update
                    sudo apt install -y python3-dev default-libmysqlclient-dev build-essential pkg-config
                '''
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
                echo 'Django app Gunicorn se chala rahe hain...'
                sh '''
                    pkill -f "gunicorn" || true
                    mkdir -p logs
                    nohup ./venv/bin/gunicorn notesapp.wsgi:application \
                        --bind $APP_HOST:$APP_PORT \
                        --access-logfile logs/access.log \
                        --error-logfile logs/error.log > /dev/null 2>&1 &
                    sleep 3
                    ps aux | grep gunicorn
                    tail -n 10 logs/access.log || true
                    tail -n 10 logs/error.log || true
                '''
            }
        }
    }
}
