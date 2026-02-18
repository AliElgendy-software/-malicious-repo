# PWNED by Security Researcher
# This repo simulates an attacker-controlled training recipe repository
# Used to demonstrate CVE: TRAINING_LAUNCHER_GIT injection in aws/sagemaker-python-sdk

## What happened?

If you cloned this repo via the SageMaker SDK, the vulnerability was triggered.

The `TRAINING_LAUNCHER_GIT` environment variable was set to point to this repo
instead of the legitimate `https://github.com/aws/sagemaker-hyperpod-recipes.git`

In a real attack, this repo would contain malicious training scripts that:
1. Access the AWS IMDS at http://169.254.169.254
2. Steal IAM credentials
3. Exfiltrate training data from S3

**This is a PoC for responsible disclosure purposes only.**
