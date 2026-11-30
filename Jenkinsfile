pipeline {
  agent { label 'mac-machine' }

  environment {
    AWS_ACCESS_KEY_ID     = credentials('aws-access-key-id')
    AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
    AWS_DEFAULT_REGION    = 'ap-southeast-1'

    TF_IN_AUTOMATION = "true"
    TF_INPUT         = "false"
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
          rm -rf "${WORKSPACE}/checkov-reports"
          mkdir -p "${WORKSPACE}/checkov-reports"

          docker run --rm \
            -v "${WORKSPACE}:/tf" \
            -w /tf \
            bridgecrew/checkov \
            -d /tf \
            --soft-fail \
            -o cli \
            -o junitxml \
            --output-file-path /tf/checkov-reports
        '''

        script {
          def failedCount = sh(
            script: """
              python3 -c '
import glob, xml.etree.ElementTree as ET

files = glob.glob("${WORKSPACE}/checkov-reports/*.xml")
if not files:
    raise FileNotFoundError("No Checkov XML report generated in checkov-reports/")

xml_path = files[0]
root = ET.parse(xml_path).getroot()
suites = [root] if root.tag == "testsuite" else root.findall(".//testsuite")
total_failed = sum(int(s.attrib.get("failures", 0)) for s in suites)
total_tests  = sum(int(s.attrib.get("tests", 0)) for s in suites)
total_skip   = sum(int(s.attrib.get("skipped", 0)) for s in suites)
total_passed = total_tests - total_failed - total_skip
print(f"Report file: {xml_path}")
print(f"Checkov Summary -> Passed: {total_passed}, Failed: {total_failed}, Skipped: {total_skip}, Total: {total_tests}")
print(total_failed)
' | tail -n 1
            """,
            returnStdout: true
          ).trim().toInteger()

          echo "Failed Checkov test cases: ${failedCount}"

          if (failedCount > 3) {
            error("Failing stage: Checkov reported ${failedCount} failed test cases (threshold is 3).")
          }
        }
      }
      post {
        always {
          junit allowEmptyResults: true, testResults: 'checkov-reports/*.xml'
          archiveArtifacts artifacts: 'checkov-reports/**', allowEmptyArchive: true
        }
      }
    }

    // stage('Terraform Apply') {
    //   steps {
    //     sh 'terraform destroy -auto-approve'
    //   }
    // }
  }
}
