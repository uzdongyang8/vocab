pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh '''pip install -r requirements.txt
python manage.py runserver'''
      }
    }

  }
}