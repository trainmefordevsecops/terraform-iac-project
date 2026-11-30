pipeline {
  agent { label 'mac-machine' }

  environment {
    AWS_ACCESS_KEY_ID     = credentials('aws-access-key-id')
    AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
    AWS_DEFAULT_REGION    = 'ap-southeast-1'

    TF_IN_AUTOMATION = "true"
    TF_INPUT = "false"
  }

  stages {

    stage('Verify AWS') {
      steps {
        sh '''
          aws sts get-caller-identity
          terraform --version
        '''
      }
    }

    stage('Terraform Init') {
      steps {
        sh 'terraform init -input=false'
      }
    }

    stage('Terraform Plan') {
      steps {
        sh 'terraform plan -out=tfplan'
      }
    }
    stage('Checkov Scan') {
      steps {
        sh '''
          docker run --rm \
            -v "${WORKSPACE}:/tf" \
            -w /tf \
            bridgecrew/checkov \
            -d /tf \
            --soft-fail
        '''
      }
    }

//    stage('Terraform Apply') {
//     steps {
//        sh 'terraform destroy -auto-approve'
//     }
//   }
  }
}

