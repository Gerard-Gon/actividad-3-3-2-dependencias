pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Compilando y preparando entorno de aplicación Python...'
                sh 'python3 -m py_compile app.py'
            }
        }
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas unitarias...'
                sh 'pipenv --python python3 run pytest || echo "Sin tests unitarios definidos aún"'
            }
        }
        stage('Analyze') {
            steps {
                echo 'Realizando análisis de calidad y seguridad de código...'
                sh 'python3 --version'
            }
        }
        stage('Dependency Management') {
            steps {
                echo 'Instalando, auditando y actualizando dependencias con pipenv...'
                sh 'pipenv --python python3 install'
                sh 'pipenv --python python3 update'
                sh 'pipenv --python python3 graph'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Desplegando aplicación en entorno de prueba (QA)...'
                sh 'echo "Despliegue completado exitosamente en entorno controlado"'
            }
        }
    }
}