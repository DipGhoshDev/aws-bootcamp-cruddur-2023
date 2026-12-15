# Week 0 — Billing and Architecture

# Getting the AWS CLI Working

We'll be using the AWS CLI often in this bootcamp, so we'll proceed to installing this account.

## Install AWS CLI

  - We are going to install the AWS CLI when our Gitpod environment launches.
  - We are going to set AWS CLI to use partial autoprompt mode to make it easier to debug CLI commands.
  - The bash commands we are using are the same as the [AWS CLI Install Instructions](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

Update our `.gitpod.yml` to include the following task. (when we will update this code inside our ```.gitpod.yml``` file and when we will open this repository to GitPod google chrom extension it will perform the task and it will download the aws cli inside the GitPod terminal and after successfully install aws cli inside your gitpod you will be able to run aws command in GitPod terminal)
   ```yaml
    tasks:
    - name: aws-cli
        env:
        AWS_CLI_AUTO_PROMPT: on-partial
        init: |
        cd /workspace
        curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
        unzip awscliv2.zip
        sudo ./aws/install
        cd $THEIA_WORKSPACE_ROOT
    vscode:
    extensions:
        - 42Crunch.vscode-openapi
   ```    

# Create a New User and Generate AWS Credentials

  - Go to the [IAM Users Console](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-1#/users) and create a new user.
  - Enable `console access` for the user.
  - Create a new `Admin` Group and apply `AdministratorAccess`.
  - Create the user and go find and click into the user.
  - Click on `Security Credentials` and `Create Access Key`.
  - Choose AWS CLI Access.
  - Download the CSV with the credentials.

# Set Env Vars

We will set these credentials for the current GitPod bash terminal.(if we follow this process and if we close the terminal we have to do the samething and connect user creadential again)

```bash
export AWS_ACCESS_KEY_ID=""
export AWS_SECRET_ACCESS_KEY=""
export AWS_DEFAULT_REGION=us-east-1
```

We'll tell Gitpod to remember these credentials if we relaunch our workspaces.

```bash
gp env AWS_ACCESS_KEY_ID=""
gp env AWS_SECRET_ACCESS_KEY=""
gp env AWS_DEFAULT_REGION=us-east-1
```

# Check that the AWS CLI is working on the GitPod terminal and you are the expected user

```bash
aws sts get-caller-identity
```

You should see something like this:

```json
{
    "UserId": "AIFBZ...ET4EK4",
    "Account": "655602346534",
    "Arn": "arn:aws:iam::655602346534:user/andrewcloudcamp"
}
```
