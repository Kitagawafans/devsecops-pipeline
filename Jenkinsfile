pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Compilando el codigo fuente...'
                sh 'javac HelloWorld.java'
            }
        }
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas unitarias...'
                sh 'java HelloWorld | grep "Hola DevSecOps"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Desplegando en entorno de prueba...'
                sh 'mkdir -p entorno_prueba && cp HelloWorld.class entorno_prueba/ && ls -la entorno_prueba'
            }
        }
    }
}
