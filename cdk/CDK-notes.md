![](#toc)
# Table of Contents
1. ![Preface](CDK-notes.md#preface)
2. ![Terminology](CDK-notes.md#terminology)
3. ![General Info](CDK-notes.md#general-info)
4. ![Installing AWS CDK](CDK-notes.md#installing-aws-cdk)
5. ![High Level Workflow to Create an App](CDK-notes.md#high-level-workflow)
6. ![App LifeCycle](CDK-notes.md#app-life-cycle)
7. ![Creating a Python CDK App](CDK-notes.md#creating-python-cdk-app)
8. ![Appendix A](CDK-notes.md#appendix-a)
9. ![Appendix B: Python alternatives and pip](CDK-notes.md#appendix-b)
10. ![Troubleshooting](CDK-notes.md#troubleshoot)
11. ![Usefull Links](CDK-notes.md#links)

Preface
=======

This is a working document to capture a summary of important concepts
and topics related to AWS Cloud Development Kit (CDK).

Terminology
===========

***CDK:*** A software development framework for defining cloud
infrastructure in code and provisioning it through AWS CloudFormation.

***Stack***: A collection of resources that are put together as a single
unit of deployment. Within stacks, you define resources, or other
contstructs that eventually contain resources.

> Python example:
> Table 1 – Sample stack using 2 resources (SQS queue and SNS topic)
>
from aws_cdk import (
     aws_iam as iam,
     aws_sqs as sqs,
     aws_sns as sns,
     aws_sns_subscriptions as subs,
     core
)
>
from .hello_construct import HelloConstruct
class MyStack(core.Stack):
>
    def __init__(self, scope: core.Construct, id: str, **kwargs) -> None:
        super().__init__(scope, id, **kwargs)
>
        queue = sqs.Queue(
            self, "MyFirstQueue",
            visibility_timeout=core.Duration.seconds(300),
        )
>
        topic = sns.Topic(
            self, "MyFirstTopic",
            display_name="My First Topic"
        )
>
        topic.add_subscription(subs.SqsSubscription(queue))
>
        hello = HelloConstruct(self, "MyHelloConstruct", num_buckets=4)
        user = iam.User(self, "MyUser")
        hello.grant_read(user)

***Construct***: represents a reusable cloud component. Constructs are
the *basic building blocks* of AWS CDK applicaions. A construct
encapsulates everything AWS CloudFormation needs to create the
component. It can represent a single resource (eg. S3 bucket) or a
higher-level component consisting of multiple AWS CDK resources (eg., S3
bucket and DynamoDB). Constructs are composed into stacks and apps.
There are two different levles of constructs:

-   Low-Level or CFN Resources: Represent all of the AWS resources that
    are available in AWS CloudFormation. For example, s*3.CfnBucket*
    respresents the
    [AWS::S3::Bucket](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-s3-bucket.html)
    CFN Resource.

-   High-Level: A level of abstraction on top of CFN that hides the
    details and provides convenience methods. Example: *s3.Bucket*
    class.

The AWS Construct Library includes even higher-level constructs that
are called *patterns*. These constructs are designed to help you
complete common tasks in AWS, often involving multiple kinds of
resources. Example:
[aws-ecs-patterns.LoadBalancedFargateService](https://docs.aws.amazon.com/cdk/api/latest/python/aws_cdk.aws_ecs_patterns/LoadBalancedFargateService.html).
[AWS Construct
 Library](https://docs.aws.amazon.com/cdk/api/latest/docs/aws-construct-library.html)
 includes constructs that represent all the resources available on AWS.

> Python example:
> Table 2 – Sample construct
>
from aws_cdk import (
    aws_iam as iam,
    aws_s3 as s3,
    core,
)
>
>
class HelloConstruct(core.Construct):
>
    @property
    def buckets(self):
        return tuple(self._buckets)
>
    def __init__(self, scope: core.Construct, id: str, num_buckets: int) -> None:
        super().__init__(scope, id)
        self._buckets = []
        for i in range(0, num_buckets):
            self._buckets.append(s3.Bucket(self, f"Bucket-{i}"))
>    
    def grant_read(self, principal: iam.IPrincipal):
        for b in self.buckets:
            b.grant_read(principal, "*")
            
***Composition (an OOP concept that allows you to reuse code without
modeling an is-a association as you do by using inheritance)***: Key
pattern for defining higher-level abstractions through constructs. A
high-level construct can be composed from any number of lower-level
constructs, and in turn, those could be composed from even lower-level
constructs. To enable this pattern, constructs are always defined within
the scope of another construct. This scoping pattern results in a
hierarchy of constructs known as a *construct tree*. The root of the
tree represents the entire AWS CDK app.

***Initialization***: Constructs are implemetned in classes that extend
[*Construct*](https://docs.aws.amazon.com/cdk/api/latest/python/aws_cdk.core/Construct.html)
base class. You define a construct by instantiating the class. All
constructs take three parameters when they are initialized:

-   scope: The construct within which this construct is defined. You
    should almost always pass *self* for the scope

-   id: an
    [identifier](https://docs.aws.amazon.com/cdk/latest/guide/identifiers.html)
    that must be unique within the scope

-   props: a set of keyword arguments (not available in Python)

***Apps & Stacks***: The CDK application is called an app, which is
represented by the AWS CDK class
[*App*](https://docs.aws.amazon.com/cdk/api/latest/python/aws_cdk.core/App.html).
Stacks extend the
[*Stack*](https://docs.aws.amazon.com/cdk/api/latest/python/aws_cdk.core/Stack.html)
base class.

> Python example:
> Table 3 - Sample app
>
#!/usr/bin/env python3
>
from aws_cdk import core
>
from hello.hello_stack import MyStack
>
>
app = core.App()
MyStack(app, "hello-cdk-1", env={'region': 'us-east-2'})
MyStack(app, "hello-cdk-2", env={'region': 'us-west-2'})
>
app.synth()

[top](CDK-notes.md#toc)

General Info
============

-   You can use Cloud9 to develop CDK applications using Python.

-   A CDK application generates a CloudFormation template that can be
    used to generate a stack (a collection of AWS resources).

-   Use the AWS CDK to define your cloud resources in a familiar
    programming language. CDK supports TypeScript, JavaScript and
    Python.

-   [AWS Cloud Development Kit Developer
    Guide](https://docs.aws.amazon.com/cdk/latest/guide/constructs.html).

Advantages of using AWS CDK:

-   Produce an AWS CloudFormation template that can be deployed to
    provision AWS resources.

-   Use logic (if statements, for-loops, etc.) when defining your
    infrastructure.

-   Use object-oriented techniques to create a model of your system.

-   Define high level abstractions, share them, and publish them to your
    team, company, or community.

-   Organize your project into logical modules.

-   Share and reuse your infrastructure as a library.

-   Testing your infrastructure code using industry-standard protocols.

-   Use your existing code review workflow.

-   Code completion within your IDE.

The [AWS CDK
Tool](https://docs.aws.amazon.com/cdk/latest/guide/tools.html) is a
command line tool for interacting with CDK apps.  It enables developers
to synthesize artifacts such as AWS CloudFormation templates, deploy
stacks to development AWS accounts, and **diff** against a deployed
stack to understand the impact of a code change.

The [AWS Construct
Library](https://docs.aws.amazon.com/cdk/latest/guide/constructs.html)
includes a module for each AWS service with constructs that offer rich
APIs that encapsulate the details of how to create resources for an
Amazon or AWS service. The aim of the AWS Construct Library is to reduce
the complexity and glue logic required when integrating various AWS
services to achieve your goals on AWS.

Installing AWS CDK
==================

As a prerequisite, a version of Python greater than 3.5 must be
installed.

In Cloud9 terminal, follow the steps below:

> npm install -g aws-cdk
>
> Run the following command to see the version of the AWS CDK:
>
> cdk –version
>
> Run the following command to update Python language dependencies run
> the following command:
>
> pip install --upgrade aws-cdk.core

High-Level Workflow to Create an App
=========================

1.  Create the app directory in Cloud9

2.  Initialize the app (*cdk init &lt;app-name&gt; --language python*)

3.  Add code to the app

4.  Synthesize an AWS CloudFormation template for the app from the
    parent directory (*cdk synth*)

5.  Deploy the app (*cdk deploy*)

<a href="CDK-notes.md#app-life-cycle">App LifeCycle</a>
App Lifecycle
=============

![App Life Cycle Diagram](images/AppLifeCycle.png)

Creating a Python CDK App
=========================

1. Make a root directory for your project and change directory to it.
```
    mkdir <proj-name>
    cd  <proj-name>
```
2. Use the *cdk init* command to create a language-specific project. In general,
the init command uses a template that creates classes and files as a starting point
that you can further embellish with your own code based on your requirements.
```
    cdk init <app-name> --language python [template]
```
    -   Two apps are available to you for use: *sample-app* and *app*
    -   Default template is *app*

The initialization process produces a number of artifacts:
-   A *cdk.json* file in the project root directory that contains the correct configuration
for the programming language you specifiy. This json file tells the CDK Toolkit how to execute
your app, and it contains the following:
```
    {

     "app": "python3 app.py"

    }
```
-   An *app.py* Python file that instantiates the desired stack(s).
-   A *README.md* file in the project root directory that contains some of the same information
that is outlined in this document.
-   A *requirements.txt* file in the project root directory that outlines Python dependencies.
-   A *setup.py* file in the project root directory that configures a sample CDK application by 
creating a directory called *hello* under the project root directory. The newly created directory
contains:
```
    -   A Python stack class for your app (hello_stack.py) - this is where you code your application
    -   A Python construct for your app
```
-   A virtual environment within the project directory (look for .env directory under the project root directory)
-   A *tests* directory that contains some priliminary unit testing scripts
    -   Note that you can rename the hello directory and its contants to reflect your desired application name.
Just be sure to change the *name* variable in the setup.py file to reflect the name you have given your app.
3. Activate the virtualenv by issuing the following command - make sure you're in the project root directory
```
    source .env/bin/activate 
```
4. Install the required Python packages by issuing the following command.
```
    pip install -r requirements.txt
```
5. Synthesize (generate) the Cloudformation templates for the CDK app by issuing the following command.
```
    cdk synth
```
-   The synthesized template is placed in the cdk.out directory within your project by default. To validate
the template you could change directory to cdk.out and issue the following command:
```
    aws cloudformation validate-template --template-body file://<template-name>.json
```
-   To see a list of available cdk commands issue the following in the Cloud9 terminal:
```
    cdk --help
```
-   To get help on any specific cdk command issue the following in the Cloud9 terminal:
```
    cdk <command> --help (example: cdk list --help)
```

To help better understand the concepts described above, use the [CDK
Python Workshop](https://cdkworkshop.com/30-python.html).

Appendix A
==========

To configure your Cloud9 environment to use Python3.6, follow the steps
below in C9 terminal:

vi .bashrc and add the following line at the end:

- alias python='/usr/bin/python3.6'

Then source the file: . \~/.bashrc

To make sure the change has taken effect, type in: python –V and make
sure it displays: Python 3.6.8

A better method of working with multiple versions of Python is outlined
in Appendix B.

Appendix B: Python alternatives and pip
=======================================

Python Alternatives
-------------------

To change python version system-wide:

-   sudo update-alternatives --display python

Returns the following info:

> python - status is manual.
>
> link currently points to /usr/bin/python2.7
>
> /usr/bin/python2.7 - priority 2
>
> /usr/bin/python3.6 - priority 1
>
> Current \`best' version is /usr/bin/python2.7.

If “update-alternatives --display“ produces an error indicating there
are no python alternatives, do the following:

-   sudo update-alternatives --install /usr/bin/python python
    /usr/bin/python3.6 2

-   sudo update-alternatives --install /usr/bin/python python
    /usr/bin/python2.7 1

> The last number in the above commands is the priority. This means if
> no manual alternative selection is made, the alternative with the
> highest priority number will be set. In the above case, because we
> have set a priority of 2 for python 3.6 it will be set as default
> python version automatically. If you do “python --version” it should
> display Python 3.6

We can now switch between the above python alternative versions using
the following command and entering a selection number:

-   sudo update-alternatives --config python

Pip
---

To access the right pip install for the right python install use:

-   sudo python -m pip

To get a list of all Python packages that are installed use the
following command:

-   /home/ec2-user/environment/cdk-workshop/.env/bin/pip list

Important Note
--------------

The cdk init command automatically creates a virtual environment (.env
under the root directory of the project), which includes all Python
packages that are required using the latest version of Python. So,
there’s no need for the above changes. You must activate the virtual
environment by issuing the following command:

-   source .env/bin/activate

Troubleshooting
===============

If “cdk ls” and “cdk synth” return the following error:

> *Traceback (most recent call last):*
>
> *File "app.py", line 3, in &lt;module&gt;*
>
> *from aws\_cdk import core*
>
> *ModuleNotFoundError: No module named 'aws\_cdk'*

You need to activate the virtualenv that was created as part of the init
process:

-   source .env/bin/activate (make sure you are in the project directory
    when you issue this command)

Useful Links
============

<https://docs.aws.amazon.com/cdk/latest/guide/home.html>

<https://cdkworkshop.com/30-python/20-create-project/100-cdk-init.html>

<https://docs.aws.amazon.com/cdk/api/latest/docs/aws-construct-library.html>

<https://aws.amazon.com/blogs/developer/getting-started-with-the-aws-cloud-development-kit-and-python/>

<https://docs.aws.amazon.com/cdk/latest/guide/reference.html>

