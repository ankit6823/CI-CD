pipeline{
  agent any
  stages{
    stage('Information'){
      steps {
        echo 'Pipeline Started'
        sh 'pwd'
        sh 'date'
        sh 'whoami'
        
      }
    }
     stage('Build'){
       steps {
         echo 'Building Application'
       }
     }
    stage('Test'){
          steps {
            echo 'Testing Application'
          }
    }
      stage('Deploying'){
        steps {
          echo 'Deploying the Application'
        }
      }
          
  }
}
  
