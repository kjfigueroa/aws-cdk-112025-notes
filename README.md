# AWS CDK Training Project

This project is focused on learn how to make an application using Python3 (a web application preferable).

### Goal

This project builds a minimal production-grade workflow: 
- Develop a Python web application
- Containerize it with a custom Ubuntu-based image
- Deploy it first on EC2 and later on ECS
- Automate it using AWS CDK
- Integrate CI/CD with CodePipeline and monitoring/observability.

I will learn how each AWS component interacts from a DevOps/SRE viewpoint: Provisioning, automation, images, OS-level dependencies, cost, security, and lifecycle management


**Phase 1: The GitHub Repo**

HTTPS|CLI
---|---
https://github.com/kjfigueroa/aws-cdk-112025.git|`gh repo clone kjfigueroa/aws-cdk-112025`


**Phase 2: The Python Web App**

Using Flask as the web framework because is easy to use.

Requirements:

```sh
# requitements.txt
   flask==3.0.0
   gunicorn==22.0.0
```

python-simple-app: [flask-auth-simple-login-app.git](https://github.com/kjfigueroa/flask-auth-simple-login-app.git)

```sh
.
├── README.md
├── app.py
├── requirements.txt
└── templates
    ├── base.html
    ├── dashboard.html
    ├── login.html
    └── register.html
```
To test only the app in local

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

**Phase 3: Build the Image-Based Using Docker**

**Phase 4: Deploy WebApp on EC2 (First Deployment Target)**

**Phase 5: Move Deployment to ECS (Second Deployment Target)**

**Phase 6: Push Docker Image to Amazon ECR**

**Phase 7: Deploy Infrastructure with AWS CDK**

**Phase 8: Add CI/CD Pipeline with AWS CodePipeline**

**Phase 9: Add Monitoring, Logs, Alerts**

**Phase 10: Destroy Everything Properly**