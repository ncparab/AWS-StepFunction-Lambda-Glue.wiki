# AWS Step Function with AWS Lambda and AWS Glue


AWS Step Functions is a web service that enables you to coordinate the components of distributed applications and microservices 
using visual workflows.

Step Functions offers a graphical console to visualize the components of your application as a series of steps. It automatically
triggers and tracks each step, and retries when there are errors, so your application executes in order and as expected, every 
time. Step Functions manages the operations and underlying infrastructure for you to ensure your application is available at 
any scale.

## Steps to Create Step Function

### STEP 1 : Create a state machine.

* select ``Get Started`` from console.

<kbd>![Step 1](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step1.png)</kbd>

* Define the state and click next 

<kbd>![Step 2](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step2.png)<kbd>

## STEP 2 : Configure your state machine

* Create IAM role - Select role from IAM console

<kbd>![Step 3](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step3.png)<kbd>

* Click on ``Create Role``

<kbd>![Step 4](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step4.png)<kbd>

* Select ``Step Function`` as a AWS service and click on ``Next:Permission``

<kbd>![Step 5](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step5.png)<kbd>

* Attach new created policies to step function. Click on ``Create Policy``.

<kbd>![Step 7](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step7.png)<kbd>

* Review and Save the policy and click the ``Next:Tags``.

<kbd>![Step 8](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step8.png)<kbd>


Following are the policies to attach to role

    1. LambdaInvokePolicy

     {
       "Version": "2012-10-17",
        "Statement": [
          {
               "Sid": "VisualEditor0",
               "Effect": "Allow",
               "Action": [
                   "lambda:CreateFunction",
                   "lambda:InvokeFunction",
                   "lambda:GetLayerVersion",
                   "lambda:GetEventSourceMapping",
                   "lambda:ListTags",
                   "lambda:GetFunction",
                   "lambda:GetAccountSettings",
                   "lambda:GetFunctionConfiguration",
                   "lambda:GetAlias",
                   "lambda:GetLayerVersionPolicy",
                   "lambda:GetPolicy"
               ],
               "Resource": "*"
             }
           ]
        }
     
    2. GlueInvokePolicy

    {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Sid": "VisualEditor0",
               "Effect": "Allow",
               "Action": "glue:*",
               "Resource": "*"
             }
          ]
       }


* Attache the policies to role 

<kbd>![Step 6](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step6.png)<kbd>


* review and name the role and create it.

<kbd>![Step 10](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step10.png)<kbd>

* Configure the state machine with the created role as follows

<kbd>![Step 11](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step11.png)<kbd>

* DashBoard is looks like this.

<kbd>![Step 12](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step12.png)<kbd>

## STEP 3 : Start new execution as follow.

* Click on state machine which you created and then click on ``Start Execution``

<kbd>![Step 13](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step13.png)<kbd>

* See the flowchart of tasks mentioned in the step function

<kbd>![Step 14](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step14.png)<kbd>

* Once you start execution your connected lambda function and glue job started running

<kbd>![Step 15](https://github.com/ncparab/AWS-StepFunction-Lambda-Glue/blob/master/docs/images/step15.png)<kbd>




