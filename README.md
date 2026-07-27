## Jenkinsfile Improvement Using ChatGPT

The initial Jenkins pipeline solution only installed the Apache2 web server.
It did not verify whether the service was running, did not test the deployed
website, did not analyse Apache logs, and did not preserve the build results.

ChatGPT was used to analyse the requirements and propose an improved Jenkinsfile.

The improved solution contains the following stages:

1. Checkout repository from GitHub.
2. Install Apache2 and curl.
3. Deploy a custom HTML page.
4. Configure a test endpoint for generating an HTTP 500 error.
5. Verify that Apache2 is running and returns HTTP 200.
6. Generate HTTP 404 and HTTP 500 test requests.
7. Analyse Apache access and error logs.
8. Save the Apache logs as Jenkins build artifacts.

Additional improvements include:

- `set -euo pipefail` for safer shell command execution;
- Apache configuration validation with `apache2ctl configtest`;
- automatic verification of HTTP response codes;
- separate and clearly named pipeline stages;
- prevention of concurrent deployments;
- restricted sudo permissions for the Jenkins system user;
- archived log files for further review.

This solution is more reliable because the pipeline does not only install
Apache2. It also verifies the deployment, generates test errors, checks the
server logs, and fails automatically if one of the required checks does not pass.
