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

## Enable Billing

We need to turn on Billing Alerts to receive alerts...

- In your Root Account, go to the [Billing Page](#).
- Under `Billing Preferences`, choose `Receive Billing Alerts`.
- Save Preferences.

# Create an AWS Budget with ```CLI```

[aws budgets create-budget](https://docs.aws.amazon.com/cli/latest/reference/budgets/create-budget.html) (NOTE: On left hand side you will be able to see ```example``` menu item click on it and you will be able to see the example of that command)

### Get your AWS Account ID

```bash
aws sts get-caller-identity --query Account --output text
```

- Supply your AWS Account ID.
- Update the JSON files.
- This is another case with AWS CLI; it's much easier to use JSON files due to lots of nested JSON.

Run the following command:

```bash
aws budgets create-budget \
    --account-id AccountID \
    --budget file://aws/json/budget.json \
    --notifications-with-subscribers file://aws/json/budget-notifications-with-subscribers.json
```

```NOTE:``` you can take the AccountID from your AWS account and our ```budget.json``` file is located in aws/json directory you can check and also for ```budget-notifications-with-subscribers.json``` and after running this command if you go to AWS console in browser and go to ```AWS Budget``` dashboard and you will be able to see our budget is created according to our ```budget.json``` and ```budget-notifications-with-subscribers.json```

# Create an AWS Budget with AWS Console

  * Go to ```AWS Budget``` dashboard and create a new aws budget

  * For ```Budget Setup``` select ```Customized```

  * For ```Budget Types``` select ```Cost Budget```

  * Then click on ```Next button```

# Creating a Billing Alarm

### Create SNS Topic

- We need an SNS topic before we create an alarm.
- The SNS topic is what will deliver us an alert when we get overbilled.
- [aws sns create-topic](https://docs.aws.amazon.com/cli/latest/reference/sns/create-topic.html)

We'll create an SNS Topic:

```bash
aws sns create-topic --name billing-alarm
```

This will return a TopicARN.

We'll create a subscription using the TopicARN and our email:

```bash
aws sns subscribe \
    --topic-arn="Provide TopicARN" \
    --protocol=email \
    --notification-endpoint=your@email.com
```

Check your email and confirm the subscription.

```NOTE:``` If you don't want to do this with ```CLI``` you can do this in AWS console go to ```AWS Billing``` console and on the left hand-side bar you will be able to see the ```billing preference``` menu item click on it and you will be able to see this kind of page

![image](/Image/AWS-biling-preference.png)

here as you can see which gmail we have provide here in the email our email will sent from the AWS and here as you can see we have select lot's of thing and this selected thing will be present with our sended email which email AWS will sent And from here you can click on ```Manage billing``` link which will redirect you to the AWS ```CloudWatch``` console or your can go AWS ```CloudWatch``` console and create alarm.

## Create Alarm

- [aws cloudwatch put-metric-alarm](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/put-metric-alarm.html)
- [Create an Alarm via AWS CLI](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- We need to update the configuration JSON script with the TopicARN we generated earlier.
- We are using a JSON file because `--metrics` is required for expressions, so it's easier to use a JSON file.

```bash
aws cloudwatch put-metric-alarm --cli-input-json file:///aws/json/alarm-config.json
```

```NOTE:``` In this file location we have ```alarm-config.json``` file where we have defined json data after that run this command after successfully run this command go to ```CloudWatch``` console and then click on ```alarms``` menu item on the left hand sidebar and you will be able to see the created alarms.

#### Create CloudWatch Alarm for Billing (Make sure you are in the N Verginia region):

  * Go to AWS ```CloudWatch``` console and then click on the left hand side ```Alarms``` menu item then click on ```in alarm```

  * After thant click on the ```Create Alarm``` button then click on ```select metric``` button and then under ```browse``` tab you will be able to see the ```biling``` click on it.

  * After that click on ```total estimated charges```

  * After that select the currency.

  * After that click on ```select metric``` button on the buttom.

  * After that provide any ```Metric Name``` whatever you want and then scroll down and provide any mount of money(Suppose you have provide 10 that's mean if AWS const is going over then 10 doller/taka AWS will sent you an alart). Then click on ```Next``` button

  * After that for ```SNS topic``` section select ```Create new SNS topic``` and provide you email. in which email AWS ```CloudWatch``` will send you an alart message. Then click on ```Next``` button

  * After that provide any alarm name what ever you want. Then click on ```Next``` button after that click on ```Create alarm``` button it will create our AWS ```CloudWatch``` alarm for billing.

#### Create Budget:

  * Go to ```AWS Billing``` console and on the left hand side menubar under ```cost management``` you will be able to see the ```budgets``` menu item click on it.

  * After that click on ```Create budget``` button

  * After that for ```Templates``` select ```Monthly cost budget``` then provide your budget name, budget amount and email address as well then scroll down and create the budget.

#### Cost Allocation  

  * Go to ```AWS Billing``` console and on the left hand side menubar you will be able to see ```Cost allocation tags``` where you can see ```user created tags``` and ```AWS default tags``` list.

  * If you want to create a tag then go to ```EC2``` console and then go to ```EC2``` instance list among them select any EC2 instance and it will show you a tab below ```tag```. Click on ```tag``` tab and then click on ```manage tag``` and from there you will be able to create a new tag. 

  * Go to ```AWS Billing``` console and on the left hand side menubar you will be able to see ```Cost allocation tags``` where you can see ```user created tags``` and ```AWS default tags``` list. and activate all ```user created tags``` tags.

#### Cost Explorer

  * Go to ```AWS Billing``` console and on the left hand side menubar you will be able to see ```Cost explorer``` menu item click on it.

  * Then click on ```Launch Cost Explorer``` button and it will redirect you inside the Cost Explorer. After that click on ```Cost Explorer``` menu item on the left hand side and from there you will be able to see the cost and you will be able to filter the cost.(NOTE: This is Felpful for Finance team). After that click on ```Reports``` menu item you will be able to see the reports

#### Creadit

  * Go to ```AWS Billing``` console and on the left hand side menubar you will be able to see ```Creadits``` menu item click on it.

  * Here you can see your creadits and you will be able to store a new ```Redeem Creadit``` for create a new voucher.

#### Pricing

  * Go to web-browser and search for (https://aws.amazon.com/ec2/pricing/on-demand/) and scroll down you will be able to filter and according to the filer it will show the cost of that EC2 instance like what it will charge hourly.

  * OR if you go to the ```AWS Calculator``` console and set the same filter here and the AWS monthly cost will show less then your calculated amount according to the above way.

#### Free Tier Details

  * If you to with this link and scroll down a little bit you will be able to see the filter and through the filter you will be able to filter all free services and paid services and always free serveces and if you click any services from there it will show you indetails about that service how long it will provide free services and etc etc (https://aws.amazon.com/free/?p=ft&z=subnav&loc=2&refid=ft_ec2)

# Important (summary)

  * Bydefault ```IAM``` User will not be able to see the billing information if you provide IAM User to access Biling information so you need to provide access from the ```Root``` User.

  * Go to ```AWS Billing``` console in web browser and in the left hand side bar you will be able to see the ```Free tier``` menu item click on it you will be able to monitor all services free tier range

  * In AWS Free Tier we can create upto ```10``` ```CloudWatch``` alarm.

  * Setup ```CloudWatch``` alarm for Biling you need to make sure you are in ```N Verginia``` region

  * If you set Multiple budgets it may charge you. Do not set more then ```2``` budgets otherwise it will charge you.

# AWS Security

#### What is Cloud Security ?

  Cybersecurity that protects the data, applications, and services associated with Cloud environments from both external and internal security threats.

#### Why care about Cloud Security ?

  * Reducing impact of breach

  * Protecting network, applications, services in cloud environments against malicious data theft

  * Reducing the human error reponsible for data leaks

#### Why Cloud Security requires practice ?

  * Complexity

  * Always chasing our tail with New Services announced through the year

  * Bad Hackers are improving their game - AI etc why should

## Best security practice

  1. ```Add MFA(Multifactor Authentication) to Root User```

  2. ```Create an Organization Unit```

     ![image](/Image/AWS-organization.png)    

   * Go to AWS console and search for ```AWS Organization``` service and go to it's dashboard

   * After that click on ```AWS accounts``` menu item it will show the ```Organization``` list among this list select ```Root``` and then click on ```actions``` button then click on ```Create new``` and create an new ```organization``` with ```Name``` and ```Tag```.

   ```NOTE:``` Suppose you have created multiple Organizations and inside each organization you have lots of users and if you want to move user from one Organization to another Organization you can do this easisy go inside that organization and then select user the click on actions button in there you will be able to see the move button click on that button and then select which organization you want to move this user And inside one Organization you can create a multiple organization that means you can create nested organization inside one Organization. Suppose we have create Organization ```Active Accounts``` and ```Standby Accounts``` and as you know in AWS account activation take time so you can keep the creating account into ```Standby Accounts``` Organization and when the account is ready to use you can move that users account to ```Active Accounts``` Organization.

  3. Enable ```AWS Cloud Trail``` (it's like a auditing service)

   * Go to AWS console and search ```CloudTrail``` service and go inside ```CloudTrail``` dashboard.

   * Inside dashboard you will be able to see the event history. it will hold the event record what ever you will do in AWS it will hold the record. That's why it's called auditing service.

   * If you want you can create a new ```trail``` so for that you just need to click on ```Create trail``` button and provide a trail name and also click on ```Enable for all account in my organization``` tickmark and also provide any S3 bucket arn in ```trail log bucket and folder``` input field and for ```AWS KMS Alias``` provide any name and if you want you can create tag(Good to use tag).

   * Then click on ```Next``` button. after that select all ```Even type``` "Management Event", "Data Event" and "Insight Event" (if you enable "Data Event" and "Insight Event" it will charge you so only select the "Management Event") and scroll down you will be able to see the ```management event``` section all from this section after that scroll down a bit you will be able to see the ```Data Events``` section

   * From the ```Data event```  section select ```S3``` for ```Data event type``` input

   * Scroll down a bit you will be able to see ```Insights events``` section there will be two type of events ```API Call rate(if you enable or tick it will charge money)``` and it does basically suppose your API Rate Limit is one thousand per second and suppose our limit reach some how. If it's going over then one thousand per second it will send an alart.

   * Then click on ```Next``` button and review all the things and Click on ```Create Trail``` button (it will cost you a little amount of money like few USD sent)

  4. Create ```IAM``` Users

     ![image](../Image/AWS-IAM-tips.png)

   * ```From the Root user create an ```IAM``` user with permission to Create new ```IAM``` users from that ```IAM``` user. It a best security practice. Do not create an ```IAM``` users from the Root users again and again it's not a good security practice```

  5. Create AWS ```IAM Roles```

     ![image](/Image/AWS-IAM-Roles.png)
   