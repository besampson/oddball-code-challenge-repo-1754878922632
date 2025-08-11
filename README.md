# oddball-code-challenge-repo-1754878922632

# Coding Challenge

## Problem Description

Oddball is building tooling to automate and improve CI/CD pipelines for Federal programs, focusing on security, reliability, and repeatability in cloud infrastructure deployments. As a DevOps Engineer, you will help create a tool that manages deployment pipelines and integrates with AWS services using Infrastructure as Code (IaC) principles.

Your task is to implement a simplified CLI tool that manages deployment pipelines and AWS environment configurations. This tool should allow users to:

- Define pipelines with multiple stages (e.g., build, test, deploy)
- Manage AWS environment configurations (e.g., ECS clusters, S3 buckets)
- Simulate pipeline execution with logging of each stage status
- Validate pipeline definitions and environment configurations against basic security and compliance checks (e.g., no public S3 buckets, ECS clusters must be in a specified region)
- Export pipeline definitions to a Terraform-like JSON format for further IaC processing

You will be provided some starter code files to build upon. The starter code contains a few subtle bugs and incomplete implementations that you need to identify and fix.

---

## Requirements

- Implement pipeline creation and management features:
  - Pipelines consist of ordered stages.
  - Each stage has a name and an action (e.g., build, test, deploy).
  - Support adding, removing, and listing stages.
- Implement AWS environment configuration management:
  - Support ECS cluster and S3 bucket configurations.
  - Validate configurations against the following rules:
    - S3 buckets must not be public.
    - ECS clusters must be deployed in the `us-east-1` region.
- Implement a method to simulate pipeline execution:
  - Each stage should “run” and produce a success or failure log.
  - Fail the pipeline if any stage fails.
- Implement export functionality:
  - Export the pipeline configuration and AWS environment settings to JSON in a format inspired by Terraform.
- Include basic security checks in validation and execution steps.
- Your code should be modular and follow good DevOps scripting practices.
- Write meaningful logs during pipeline simulation.
- Use Python 3.8+ for this challenge.

---

## Technical Specifications

- Language: Python 3.8+
- You will work with three starter files:
  - `pipeline.py` — Contains classes for Pipeline and Stage management.
  - `aws_config.py` — Contains classes for managing AWS ECS and S3 configurations.
  - `cli.py` — A minimal CLI interface to interact with pipelines and AWS configs.
- The starter files include intentional bugs and missing functionality.
- You may add helper classes or functions as needed.
- No external packages are allowed except the Python Standard Library.

---

## Evaluation Criteria

- Correctness: Does the solution meet the functional requirements?
- Bug fixing: Are the bugs in the starter code identified and fixed?
- Code quality: Is the code clean, modular, and maintainable?
- Logging and error handling: Are failures and validations properly logged?
- Security awareness: Are the basic security rules enforced?
- Documentation: Is the code and usage clearly documented?
- Usability: Is the CLI intuitive and functional?

---

## Submission Instructions

- Submit your completed code files (`pipeline.py`, `aws_config.py`, `cli.py`) in a single zip or repo.
- Include a README.md with instructions on how to run your tool.
- Describe any bugs you found and fixed in the starter code.
- Provide examples of pipeline and AWS configuration usage.
- Your submission will be tested against additional test cases for correctness and robustness.

---

# Starter Code Files

---

### pipeline.py

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

class Stage:
    def __init__(self, name: str, action: str):
        self.name = name
        self.action = action
        self.status = "pending"

    def run(self):
        logger.info(f"Running stage: {self.name} with action: {self.action}")
        if self.action not in ["build", "test", "deploy"]:
            logger.error(f"Unknown action {self.action} in stage {self.name}")
            self.status = "failed"
        else:
            # Simulate success for build and test, deploy randomly fails
            if self.action == "deploy":
                import random
                if random.choice([True, False]):
                    self.status = "success"
                else:
                    self.status == "failed"
            else:
                self.status = "success"

        logger.info(f"Stage {self.name} finished with status: {self.status}")
        return self.status

class Pipeline:
    def __init__(self, name: str):
        self.name = name
        self.stages = []

    def add_stage(self, stage: Stage):
        self.stages.append(stage)

    def remove_stage(self, stage_name: str):
        for s in self.stages:
            if s.name ==