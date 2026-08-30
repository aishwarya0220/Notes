# Devops fundamentals

Docker and Devops??

Absolutely. Let’s make Docker and DevOps very simple.

1. First: What problem are we trying to solve?

Imagine you build a website on your laptop.

It works perfectly:

“It works on my machine! 😎”

Then you give it to another developer, and they say:

“It doesn't work on my machine. 😭”

Why?

Because your laptop might have:

Python 3.12
PostgreSQL
Certain libraries
Certain environment variables
Certain operating-system settings

But their computer might have different versions/settings.

This is one of the problems Docker helps solve.

2. What is Docker?

Docker is a tool that packages your application together with the things it needs to run.

Think of Docker like a box/container.

Suppose you have an application:

My Application
      +
Python
      +
Libraries
      +
Configuration
      +
Other dependencies


Docker puts these things into a container:

┌─────────────────────────────┐
│       Docker Container      │
│                             │
│   My Application             │
│   Python                     │
│   Libraries                  │
│   Configuration              │
│                             │
└─────────────────────────────┘


Now you can give that container to someone else.

They don't need to manually install everything.

They can simply run the container.

Simple example

Without Docker:

Developer A:
Install Python
Install PostgreSQL
Install libraries
Configure everything
Run application


Developer B:

Install Python
Oops, wrong version
Install libraries
Oops, dependency problem
Configure database
Fix environment
Finally run application


With Docker:

Developer A
     ↓
Build Docker container
     ↓
Give container to Developer B
     ↓
Developer B runs container
     ↓
Application works


That's the basic idea.

3. Why is it called a "container"?

Think about a shipping container 📦.

A company puts something inside a standard container.

It doesn't matter whether the container travels by:

Ship
Train
Truck

The container stays the same.

Docker does something similar for software.

Your application is packaged into a standard software container.

                 Docker Container
                       ↓
       ┌──────────────────────────┐
       │        Application       │
       │        Dependencies      │
       │        Configuration     │
       └──────────────────────────┘
             ↓       ↓       ↓
           Laptop   Server   Cloud


The goal is:

Build once, run consistently in different environments.

4. What is DevOps?

Now let's talk about DevOps.

DevOps is bigger than Docker.

The word comes from:

Development + Operations

Developers
     +
Operations
     ↓
   DevOps


Developers write the application.

Operations/infrastructure teams make sure the application can:

Run
Deploy
Scale
Stay available
Be monitored
Be updated safely

DevOps brings these activities together.

5. Imagine a food restaurant 🍕

Imagine you're running a pizza restaurant.

A developer is like the chef.

They create the pizza.

But creating the pizza isn't enough.

You also need people/processes to:

Buy ingredients
Prepare the kitchen
Take orders
Deliver pizzas
Monitor the restaurant
Handle problems
Serve lots of customers

That's similar to software.

A developer writes:

Application


But then you need to get that application to users.

Developer writes code
        ↓
Test code
        ↓
Build application
        ↓
Deploy application
        ↓
Run application
        ↓
Monitor application
        ↓
Fix problems
        ↓
Deploy new version


DevOps is about making this whole process efficient and reliable.

6. Why do we need DevOps?

Imagine a company has 50 developers.

Every day they produce new code.

Without automation, someone might have to manually do this:

Developer finishes code
        ↓
Send code to operations team
        ↓
Operations manually build it
        ↓
Manually test it
        ↓
Manually copy files to server
        ↓
Restart application
        ↓
Check if it works


That's slow and error-prone.

DevOps tries to automate this.

For example:

Developer
    ↓
git push
    ↓
Automatic testing
    ↓
Automatic build
    ↓
Docker image
    ↓
Automatic deployment
    ↓
Application running


This is where tools like Docker, GitHub Actions, Jenkins, Kubernetes, Terraform, AWS, etc. can come into the picture.

7. Where does Docker fit into DevOps?

This is an important distinction:

Docker ≠ DevOps.

Docker is one tool that can be used in a DevOps process.

Think:

                     DevOps
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
      Git           Docker         CI/CD
        ↓              ↓              ↓
   Code version    Containers     Automation


And there are many other tools.

For example:

Tool	Simple purpose
Git	Track code changes
GitHub	Store/share code
Docker	Package applications
GitHub Actions	Automate testing/deployment
Jenkins	Automation/CI/CD
Kubernetes	Manage lots of containers
Terraform	Create/manage infrastructure
AWS/Azure/GCP	Cloud infrastructure
Prometheus/Grafana	Monitoring

You don't need to learn all of these at once.

8. A real-world example

Suppose you create a Python application.

Your application needs:

Python 3.12
Flask
PostgreSQL
Redis
Some Python libraries


You create a Docker image.

             Docker Image
        ┌───────────────────┐
        │ Python application│
        │ Python            │
        │ Flask             │
        │ Dependencies      │
        └───────────────────┘
                  ↓
             Docker run
                  ↓
             Container
                  ↓
              Application


Now your application can run on:

Your laptop
     ↓
Test server
     ↓
AWS server
     ↓
Production server


The environment is much more consistent.

9. Docker image vs Docker container

This confuses almost everyone initially.

Think about a cake 🎂.

Docker image = recipe/template

It describes what should be inside.

Docker Image
    ↓
"Here's how to create my application environment."

Docker container = running instance
Docker Image
      ↓
   Run it
      ↓
Docker Container


So:

Image = blueprint
Container = running thing created from the blueprint

You can create multiple containers from one image.

             Docker Image
                  │
        ┌─────────┼─────────┐
        ↓         ↓         ↓
    Container  Container  Container
        1          2          3

10. What does DevOps actually do?

At a high level, DevOps tries to make this:

Code
 ↓
Build
 ↓
Test
 ↓
Deploy
 ↓
Monitor
 ↓
Improve


faster, safer, and more automated.

For example, you push code:

git push


Then automation might do:

Git push
   ↓
Run tests
   ↓
Build Docker image
   ↓
Push image to registry
   ↓
Deploy to server
   ↓
Monitor application


You don't have to manually perform every step.

11. Why are companies interested in this?

Imagine two companies.

Company A

Deploying a new version:

Takes 3 hours
Lots of manual work
Frequent mistakes

Company B

Deploying:

git push
   ↓
Automatic tests
   ↓
Automatic deployment
   ↓
Done


Company B can potentially release software much more frequently and consistently.

That's a major reason DevOps practices are valuable.

12. The easiest way to remember it

Think of software as a restaurant.

Developer:

"I created the pizza."

Docker:

"I'll package the pizza/environment so it can be delivered consistently."

DevOps:

"I'll organize and automate the entire process from creating the pizza to testing, delivering, monitoring, and updating it."

The big picture
                 SOFTWARE COMPANY

Developer writes code
         ↓
       Git
         ↓
    Automated tests
         ↓
      Docker
         ↓
    Docker image
         ↓
   Deployment / CI-CD
         ↓
     Cloud / Server
         ↓
    Application runs
         ↓
      Monitoring
         ↓
    Fix / Improve
         ↓
       Repeat


So if you're starting from zero, I would remember just these three things:

Docker:

"Package my application so it runs consistently."

DevOps:

"Make building, testing, deploying, and operating software faster and more reliable."

Why we need them:

"Modern applications are too complex to manage reliably with everything done manually."

The easiest way to understand the whole DevOps world is to imagine that you're running and delivering a food delivery app.

We'll go in this order:

Git → Linux → Docker → CI/CD → Kubernetes → Cloud

1. Git — "Keep track of my code"

Imagine 5 developers are building an application together.

One developer changes the login page.

Another changes the payment system.

Another fixes a bug.

You need a system that remembers:

Who changed what?
When did they change it?
What was the code before?
Can we go back to an older version?
Can multiple developers work at the same time?

That's what Git does.

Think of Git as a "save history" system for code.

Without Git:

project_final
project_final_new
project_final_new2
project_final_really_final
project_final_really_final_NEW


😵‍💫

With Git:

Version 1
   ↓
Version 2
   ↓
Version 3
   ↓
Version 4


You can go back to previous versions.

For example:

git add .
git commit -m "Added login"
git push


Very simply:

Developer
    ↓
Changes code
    ↓
Git records changes
    ↓
Pushes code
    ↓
GitHub/GitLab

Git vs GitHub

These are different.

Git = the technology that tracks your code history.

GitHub = a service where Git repositories can be stored and collaborated on.

Think:

Git = notebook
GitHub = online place where you keep/share the notebook

2. Linux — "The environment where applications run"

Now imagine your application needs to run on a server.

A lot of servers use Linux.

Linux is an operating system, just like:

Windows
macOS
Android

But Linux is extremely common in servers and cloud infrastructure.

Linux dominates servers/cloud because it is lightweight, stable, flexible, highly automatable, and has a huge open-source ecosystem.

Minimal footprint: Can run without a GUI, leaving more CPU/RAM for applications.

Excellent automation: Powerful command line and scripting make it easy to manage thousands of servers automatically.

Open source: Source code is available, highly customizable, and Linux itself usually doesn't require per-server OS licensing fees.

Huge server ecosystem: Strong support for Nginx, Apache, PostgreSQL, Redis, Docker, Kubernetes, Python, Go, etc.

Unix philosophy: Built around small tools, files/interfaces, command-line control, and remote administration—very suitable for servers.

Cloud-friendly: Works well with virtualization, containers, Kubernetes, infrastructure-as-code, and large-scale deployments.

Historical advantage: Linux grew alongside the Internet and became deeply embedded in web hosting and cloud infrastructure.

Why does DevOps need Linux?

Because eventually you will be dealing with servers.

For example:

Developer
    ↓
Git
    ↓
Application
    ↓
Linux Server
    ↓
Application running


So:

Linux = learn how the server environment works.

When someone says:

"Our production servers run Linux."

They aren't merely talking about an operating system.

They're talking about an entire ecosystem:

                 Linux ecosystem

                     Kernel
                       │
        ┌──────────────┼──────────────┐
        │              │              │
     Networking      Storage       Security
        │              │              │
        └──────────────┼──────────────┘
                       │
                    Systemd
                       │
                     Shell
                       │
          ┌────────────┼────────────┐
          │            │            │
        SSH         Containers    Services
          │            │            │
          └────────────┼────────────┘
                       │
                 Cloud platforms
                       │
          AWS / Azure / Google Cloud

That's why learning Linux is one of the highest-value foundational skills in cloud/DevOps.

4. CI/CD — "Automatically test and deliver my code"

Now we have:

Git
 ↓
Linux
 ↓
Docker


But there's a problem.

Imagine 100 developers are pushing code every day.

Someone needs to:

Get the code
   ↓
Build it
   ↓
Run tests
   ↓
Build Docker image
   ↓
Deploy it


Doing that manually would be painful.

So we automate it.

That's where CI/CD comes in.

CI = Continuous Integration

Suppose you push code:

git push


A CI system automatically says:

"New code arrived. Let me test it."

It might do:

Git push
   ↓
Run tests
   ↓
Check code
   ↓
Build application


If something is broken:

❌ Tests failed


You know before deploying.

If everything is good:

✅ Tests passed

5. CD = Continuous Delivery / Deployment

Now imagine the tests passed.

We can automatically deploy the application.

Developer
    ↓
git push
    ↓
CI
    ↓
Run tests
    ↓
Build Docker image
    ↓
CD
    ↓
Deploy
    ↓
Application updated


For example, you push code at 10:00 AM.

By 10:02 AM:

New version is running.


That's the power of CI/CD.

Tools you might encounter include:

GitHub Actions
GitLab CI/CD
Jenkins
Azure Pipelines

You don't need to learn all of them initially.

The concept is more important:

CI/CD = automate the journey from code change to tested/deployed application.

6. Kubernetes — "Manage lots of containers"

Now we have a problem.

Imagine your company becomes successful.

You have:

1 container


Easy.

Then:

10 containers


Still manageable.

Then:

500 containers


😵

You need to answer:

Which server should run this container?
What if a container crashes?
How do I create more containers when traffic increases?
How do I update containers?
How do I distribute traffic?
How do I make sure enough copies are running?

That's where Kubernetes comes in.

7. Kubernetes in simple terms

Kubernetes is a system for managing containers at scale.

Imagine you tell Kubernetes:

"I want 5 copies of my application running."

             Kubernetes
                  ↓
       ┌──────────┼──────────┐
       ↓          ↓          ↓
   Container  Container  Container
       ↓          ↓          ↓
   Container  Container


If one crashes:

Before:

Container 1 ✅
Container 2 ❌
Container 3 ✅
Container 4 ✅
Container 5 ✅


Kubernetes can notice:

"We should have 5. One is missing."

And create another:

Container 1 ✅
Container 2 ❌
Container 3 ✅
Container 4 ✅
Container 5 ✅
Container 6 🆕


Now you're back to five healthy copies.

That's one of the big ideas behind Kubernetes.

8. Cloud — "Someone else's infrastructure that you rent"

Now where do all these servers live?

You could buy physical servers:

Buy server
↓
Put it in building
↓
Electricity
↓
Internet
↓
Cooling
↓
Hardware maintenance
↓
Security
↓
Replacement


That's expensive and complicated.

Instead, companies can use cloud providers.

Examples:

AWS
Microsoft Azure
Google Cloud

The cloud gives you access to infrastructure such as:

Servers
Storage
Databases
Networking
Load balancers
Security services
Kubernetes
etc.


Think of it as:

Instead of buying and maintaining all the physical infrastructure yourself, rent computing infrastructure/services from a cloud provider.

9. Now put everything together

This is the important part.

Imagine you're building Amazon-like software.

A developer writes code.

Step 1 — Git

Developer saves and shares code:

Developer
   ↓
Git
   ↓
GitHub

Step 2 — Linux

The application ultimately needs an operating environment:

Linux
   ↓
Server

Step 3 — Docker

Package the application:

Application
    +
Dependencies
    ↓
Docker Image
    ↓
Docker Container

Step 4 — CI/CD

Automate the process:

git push
    ↓
CI
    ↓
Tests
    ↓
Build
    ↓
Docker Image
    ↓
CD
    ↓
Deploy

Step 5 — Kubernetes

If you have many containers:

             Kubernetes
                  ↓
     ┌────────────┼────────────┐
     ↓            ↓            ↓
 Container     Container     Container
     ↓            ↓            ↓
 Container     Container     Container


Kubernetes manages them.

Step 6 — Cloud

Those servers can live in the cloud:

                 Cloud
                   ↓
             Linux Servers
                   ↓
              Kubernetes
                   ↓
              Containers
                   ↓
              Application
                   ↓
                 Users

10. The complete picture

Here's the diagram I'd remember:

                     👨‍💻 Developer
                          │
                          ↓
                        Git
                          │
                          ↓
                     GitHub/GitLab
                          │
                          ↓
                        CI/CD
                          │
                 ┌────────┴────────┐
                 ↓                 ↓
               Tests          Build Docker
                                   │
                                   ↓
                              Docker Image
                                   │
                                   ↓
                              Kubernetes
                                   │
                    ┌──────────────┼──────────────┐
                    ↓              ↓              ↓
                Container      Container      Container
                    │              │              │
                    └──────────────┼──────────────┘
                                   ↓
                              Linux Servers
                                   │
                                   ↓
                                  Cloud
                                   │
                                   ↓
                                Users

11. What does each one solve?

This is probably the most important table to understand.

Technology	    Main question it answers
Git	            "How do we track and collaborate on code?"
Linux	        "What operating system/environment runs our software?"
Docker      	"How do we package our application consistently?"
CI/CD       	"How do we automatically test and deploy it?"
Kubernetes  	"How do we manage many containers reliably?"
Cloud       	"Where do we get the servers/infrastructure?"

12. A real-world analogy

Imagine you're running a huge restaurant.

Git 📓

Recipe book with history.

"Who changed the recipe?"

Linux 🏠

The kitchen.

"Where does the cooking happen?"

Docker 📦

Standard food delivery box.

"How do we package the food consistently?"

CI/CD 🤖

Automated kitchen/delivery process.

"Can we automatically prepare, test and send every order?"

Kubernetes 👨‍🍳

Kitchen manager.

"We need 100 pizzas. Start more cooking stations. If one breaks, replace it."

Cloud 🏢

The building/infrastructure you rent.

"We don't want to build the entire restaurant building ourselves."

13. What should you learn first?

Don't try to learn Kubernetes and AWS immediately.

I'd recommend:

1. Linux basics
       ↓
2. Git + GitHub
       ↓
3. Docker
       ↓
4. CI/CD
       ↓
5. Cloud basics
       ↓
6. Kubernetes


And alongside them:

Networking basics
Shell/Bash
YAML
Basic scripting


You don't need to become an expert in each before moving on.

The goal is to understand how they connect.

One sentence for each

If someone asks you in an interview:

What is Git?

Git tracks changes to source code and allows developers to collaborate safely.

What is Linux?

Linux is an operating system widely used for servers and cloud infrastructure.

What is Docker?

Docker packages an application and its dependencies into containers so it can run consistently.

What is CI/CD?

CI/CD automates building, testing, and delivering/deploying applications.

What is Kubernetes?

Kubernetes manages and orchestrates containers, especially when you have many of them.

What is Cloud?

Cloud platforms provide computing infrastructure and services over the internet without you having to own and manage the physical hardware.

And finally:

Git manages the code → Linux provides the environment → Docker packages the application → CI/CD automates the delivery → Kubernetes manages the containers → Cloud provides the infrastructure.

That's the big picture of modern DevOps.



