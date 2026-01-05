# AWS Cloud Development Kit (CDK): Infrastructure as Code with Python

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![CDK](https://img.shields.io/badge/CDK-V2-red?style=for-the-badge&logo=amazon-aws)

Quick actions:
## installed the Python package installer ##
1 - I did install the python package installer, this is the command:
sudo dnf upgrade -y

2 - To manually install pip and virtalenv, this is the command:
python3 -m pip install --upgrade pip
python3 -m pip install --upgrade virtualenv

<img width="1002" height="556" alt="Screenshot 2026-01-02 at 4 14 33 PM" src="https://github.com/user-attachments/assets/49bcc509-23b5-4f74-90e2-66380855f8ef" />

## Creating my project##

1 - I created a new AWS CDK project by invoking the cdk init command:
mkdir sns-s3-stack
cd sns-s3-stack
cdk init app --language python

<img width="948" height="810" alt="Screenshot 2026-01-02 at 4 18 06 PM" src="https://github.com/user-attachments/assets/dcf4c03c-901b-4561-9c9c-786efe64159b" />


<img width="947" height="585" alt="Screenshot 2026-01-02 at 4 18 32 PM" src="https://github.com/user-attachments/assets/67b4648c-2e83-4ec9-8f09-7ee43cdac0ed" />

2 - o activate the virtual environment, I used this command:
source .venv/bin/activate

3 - pdate the branch name:
git branch -m main

4 -  ensure that the branch name is changed by listing the current branches in your repository:
git branch

5 - Install the app’s standard dependencies:
python3 -m pip install -r requirements.txt

## Using AWS CDK to create the S3 bucket and SNS topic ##


## 📖 Project Overview
This project demonstrates the transition from manual resource provisioning to **Infrastructure as Code (IaC)**. Using the **AWS CDK (Python)**, I defined cloud infrastructure as code, which was then synthesized into CloudFormation templates for automated deployment.

**The Goal:** Automatically provision a secure S3 bucket and an SNS (Simple Notification Service) topic within a reproducible and version-controlled environment.



🛠️ Skills & Tools
AWS CDK V2: Framework for modeling cloud infrastructure.

Python: Programming language used to define infrastructure constructs.

AWS CloudFormation: The underlying engine for stack deployment and state management.

Amazon S3 & SNS: The target resources provisioned.




🚀 Technical Implementation
1. Environment & Project Initialization
Package Management: Installed pip and virtualenv to manage the Python environment.

(bash)
mkdir sns-s3-stack && cd sns-s3-stack
cdk init app --language python

Project Scaffolding: ```bash mkdir sns-s3-stack && cd sns-s3-stack cdk init app --language python

Dependency Isolation: Activated a virtual environment to ensure local dependency consistency.

2. Defining Infrastructure (Constructs)
I modified sns_s3_stack.py to define high-security cloud resources:

S3 Bucket: Configured with BlockPublicAccess.BLOCK_ALL, enforce_ssl=True, and S3_MANAGED encryption.

SNS Topic: Provisioned a notification topic to serve as a message bus.

3. Deployment Lifecycle
I followed the standard CDK lifecycle to move code from a local IDE to the AWS Cloud:

Bootstrap: Prepared the environment for deployment.

Synth: Translated Python code into a CloudFormation YAML template.

Deploy: Provisioned the actual resources in the AWS account.




CDK Command Cheat Sheet
I utilized the following CLI commands to manage the infrastructure lifecycle:


Command,Purpose
cdk init,Creates a new CDK project from a template.
cdk bootstrap,Deploys the Toolkit stack (S3/IAM) required for deployments.
cdk synth,Synthesizes code into a CloudFormation template.
cdk diff,Compares local code with the stack already deployed.
cdk deploy,Deploys the resources into your AWS account.
cdk destroy,Deletes the stack and all associated resources.



📈 Key Learnings
Security by Design: Enforced security configurations (like SSL and encryption) at the code level, ensuring every deployment is compliant by default.

Automation Efficiency: CDK allows for faster, less error-prone resource creation compared to the manual AWS Management Console.

Environment Teardown: Mastered the cdk destroy command to ensure no "zombie" resources remain, which is a critical skill for cloud cost optimization.



🔧 Troubleshooting & Pro-Insights

<table>
  <thead>
    <tr>
      <th align="left">Issue</th>
      <th align="left">Likely Cause</th>
      <th align="left">Resolution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Stack Already Exists</strong></td>
      <td>A previous deployment failed or was not fully cleaned up, leaving a "Rollback Complete" state.</td>
      <td>Use <code>cdk destroy</code> or manually delete the stack in the CloudFormation console before re-deploying.</td>
    </tr>
    <tr>
      <td><strong>Bootstrap Failure</strong></td>
      <td>Missing IAM permissions for the deployment role or existing bootstrap resources in the account.</td>
      <td>Ensure the <code>CDK-LabStack-Deploy-Role</code> has appropriate permissions or use the <code>--force</code> flag if re-bootstrapping.</td>
    </tr>
    <tr>
      <td><strong>ModuleNotFoundError</strong></td>
      <td>The Python virtual environment is not active or <code>requirements.txt</code> wasn't installed.</td>
      <td>Run <code>source .venv/bin/activate</code> followed by <code>pip install -r requirements.txt</code>.</td>
    </tr>
    <tr>
      <td><strong>Access Denied (S3/SNS)</strong></td>
      <td>The IAM user executing the <code>cdk deploy</code> lacks the <code>Create</code> permissions for S3/SNS.</td>
      <td>Verify that your IAM policy includes <code>s3:CreateBucket</code> and <code>sns:CreateTopic</code>.</td>
    </tr>
  </tbody>
</table>







