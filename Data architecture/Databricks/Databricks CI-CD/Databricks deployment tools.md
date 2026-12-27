# Rest API
- Provides direct <span style="color:rgb(216, 203, 251)">access to Databricks functionality through HTTP requests</span>.
- Requires manual <span style="color:rgb(216, 203, 251)">construction of HTTP requests and handling responses</span>.
# Databricks SDK
Accelerates development; covers all public REST API operations. SDKs for:
- Python.
- Java.
- Go.
- R.
# Databricks CLI
- Easy-to-use interface for <span style="color:rgb(216, 203, 251)">automation from terminal, command prompt, or bash scripts</span>.
- Use Declarative Automation Bundles (DABs) within the CLI to <span style="color:rgb(216, 203, 251)">write infrastructure as code</span>.
# Authentication
## Web terminal
- Run CLI commands from the Databricks web terminal.
- Enables shell commands in Databricks.
- Uses the latest version of the CLI by default.
- Authentication based on the current user.
- Must be enabled.
## VS code
- Install and use the CLI locally.
- We must authenticate to Databricks.
- Use the Databricks VS Code Extension for additional features.
## Databricks notebook
- Run shell commands with `%sh` in a notebook.
- Install and use the Databricks CLI.
- Authenticate with a token to use the CLI.
# CI/CD workflows
There are different ways to orchestrate deployment:
## Manually
Using the UI.
- Easy to learn, high level.
- Time consuming.
- Error prone.
- Not a viable option for the CI/CD process.
## Programatically
Databricks REST API or SDK.
- Low-level control.
- Lots of APIs to learn.
- Lots of classes to learn.
- Time consuming to automate the entire CI/CD process.
## Terraform
Databricks Terraform provider.
- Very powerful and expressive.
- Admin tool of choice for configuration.
- Can be challenging to learn for data scientists and engineers.
## DABs
Declarative automation bundles. A tool to <span style="color:rgb(216, 203, 251)">facilitate the adoption of software engineering best practices</span>:
- Source control.
- Code review.
- Testing.
- Continuous integration and delivery.
![[Pasted image 20261213085025.png|461]]