pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Clonando repositório...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Executando build (simulado)...'
            }
        }

        stage('Test') {
            steps {
                echo 'Rodando testes (simulado)...'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Análise SonarQube (simulada)...'
            }
        }
    }

    post {
        success {
            echo 'Pipeline finalizado com sucesso!'
        }
        failure {
            echo 'Pipeline falhou!'
        }
    }
}
