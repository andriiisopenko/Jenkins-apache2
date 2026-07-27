pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout repository') {
            steps {
                checkout scm
            }
        }

        stage('Install Apache2') {
            steps {
                sh '''#!/usr/bin/env bash
set -euo pipefail

sudo /usr/bin/apt-get update
sudo /usr/bin/apt-get install -y apache2 curl
sudo /usr/bin/systemctl enable --now apache2
'''
            }
        }

        stage('Deploy web page') {
            steps {
                sh '''#!/usr/bin/env bash
set -euo pipefail

cat > index.html <<HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Jenkins Apache Deployment</title>
</head>
<body>
    <h1>Apache2 deployed successfully</h1>
    <p>This page was deployed by Jenkins Pipeline.</p>
    <p>Jenkins build: ${BUILD_NUMBER}</p>
</body>
</html>
HTML

sudo /usr/bin/install \
    -m 0644 \
    "$WORKSPACE/index.html" \
    /var/www/html/index.html
'''
            }
        }

        stage('Configure test 500 error') {
            steps {
                sh '''#!/usr/bin/env bash
set -euo pipefail

cat > error500.cgi <<'CGI'
#!/bin/bash
exit 1
CGI

chmod 0755 error500.cgi

sudo /usr/sbin/a2enmod cgid

sudo /usr/bin/install \
    -m 0755 \
    "$WORKSPACE/error500.cgi" \
    /usr/lib/cgi-bin/error500.cgi

sudo /usr/sbin/apache2ctl configtest
sudo /usr/bin/systemctl restart apache2
'''
            }
        }

        stage('Verify Apache2') {
            steps {
                sh '''#!/usr/bin/env bash
set -euo pipefail

systemctl is-active --quiet apache2

HTTP_CODE=$(curl \
    --silent \
    --output /dev/null \
    --write-out '%{http_code}' \
    http://localhost/)

echo "Apache home page returned: ${HTTP_CODE}"

test "${HTTP_CODE}" = "200"
'''
            }
        }

        stage('Generate 4xx and 5xx errors') {
            steps {
                sh '''#!/usr/bin/env bash
set -euo pipefail

HTTP_404=$(curl \
    --silent \
    --output /dev/null \
    --write-out '%{http_code}' \
    http://localhost/jenkins-test-404)

HTTP_500=$(curl \
    --silent \
    --output /dev/null \
    --write-out '%{http_code}' \
    http://localhost/cgi-bin/error500.cgi)

echo "Fake 404 request returned: ${HTTP_404}"
echo "Fake 500 request returned: ${HTTP_500}"

test "${HTTP_404}" = "404"
test "${HTTP_500}" = "500"
'''
            }
        }

        stage('Analyze Apache logs') {
            steps {
                sh '''#!/usr/bin/env bash
set -euo pipefail

sudo /usr/bin/tail \
    -n 200 \
    /var/log/apache2/access.log \
    > apache-access.log

sudo /usr/bin/tail \
    -n 200 \
    /var/log/apache2/error.log \
    > apache-error.log

awk '$9 ~ /^4[0-9][0-9]$/ || $9 ~ /^5[0-9][0-9]$/' \
    apache-access.log \
    | tee apache-4xx-5xx.log

echo "Checking generated 404 request..."
grep '/jenkins-test-404' apache-4xx-5xx.log

echo "Checking generated 500 request..."
grep '/cgi-bin/error500.cgi' apache-4xx-5xx.log
'''
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'apache-*.log',
                allowEmptyArchive: true,
                fingerprint: true
            )
        }

        success {
            echo 'Apache2 deployment and log checks completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
