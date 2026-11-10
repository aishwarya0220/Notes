
EC2 literally means rentable, stretchable computer processing power hosted on the internet

The easiest way to understand EC2 is to map it to something you already know: your own laptop/desktop.

1. What is EC2?

EC2 = Elastic Compute Cloud.

An EC2 instance is essentially a virtual computer hosted in an AWS data center.

Instead of buying a physical server:

Buy server
   ↓
Install Linux
   ↓
Connect network
   ↓
Install Node
   ↓
Deploy application


AWS lets you rent a virtual server:

AWS
 │
 └── EC2 instance
       │
       ├── CPU
       ├── RAM
       ├── Disk
       ├── Operating system
       └── Network connection


You can SSH into it and run commands just like you would on a Linux machine.

For example:

ssh ubuntu@<server-ip>


Then:

cd my-app
npm install
npm start


So the most important mental model is:

EC2 is a computer.

2. Why would you need EC2?

Suppose you have a Node.js application:

my-app/
├── package.json
├── src/
└── server.js


You can run it locally:

npm install
npm start


But your laptop isn't a good production server.

If you close your laptop:

Your laptop
   ↓
OFF ❌
   ↓
Your website
   ↓
OFF ❌


Instead:

Internet
   ↓
AWS
   ↓
EC2 server
   ↓
Node.js
   ↓
Your application


The EC2 machine stays running in AWS, so users can access your application.

3. Creating an EC2 instance

When you create an EC2 instance, you're essentially saying:

"AWS, create me a virtual computer with these characteristics."

You'll encounter several important choices.

For example:

Operating System → Ubuntu
CPU/RAM          → instance type
Disk             → EBS volume
Network          → VPC
Firewall         → Security Group
Login             → Key pair


These pieces can initially seem confusing, but they each answer a different question.

4. AMI — What operating system should the computer start with?

You'll usually choose an AMI (Amazon Machine Image).

Think of an AMI as:

A template for creating your server.

For example:

Ubuntu AMI
    ↓
New EC2 instance
    ↓
Ubuntu Linux installed


You might choose an Ubuntu image.

Or Amazon Linux.

Or another supported operating system.

So:

AMI = starting template


It's similar to choosing:

"I want this new laptop to come with Ubuntu installed."

5. Instance type — How powerful should it be?

Next you'll choose an instance type.

For example:

t3.micro
t3.small
t3.medium
...


The exact options and pricing change over time, but conceptually they represent different amounts of computing resources.

Think:

Instance type
     ↓
CPU + RAM + performance characteristics


A tiny application might need:

Small instance


A demanding application might need:

Larger instance


So:

Instance type = how powerful is my virtual computer?

6. Storage — Where do my files live?

Your EC2 instance needs storage.

AWS commonly uses EBS (Elastic Block Store) for the instance's disk.

Think of it like the SSD/HDD in your laptop.

EC2
 │
 ├── CPU
 ├── RAM
 └── EBS
       └── disk


Your application might be stored there:

/home/ubuntu/my-app/


with:

package.json
src/
node_modules/
...


So:

EBS = disk/storage attached to your EC2 instance.

7. SSH — How do I access my EC2 machine?

This is one of the first things you'll probably do.

You have your computer:

Your laptop
     │
     │ SSH
     ↓
EC2 instance


SSH lets you get a terminal on the remote machine.

You might run:

ssh -i my-key.pem ubuntu@<public-ip>


And suddenly you're interacting with the EC2 server:

ubuntu@ip-10-0-1-25:~$


You can then do:

sudo apt update
sudo apt install nginx


or:

git clone <your-repository>


or:

npm install


It's basically like opening a terminal on another computer.

8. What's the key pair?

You don't normally want anybody to be able to SSH into your server.

When creating an EC2 instance, AWS can create/use a key pair.

You receive a private key such as:

my-server.pem


You use it when connecting:

ssh -i my-server.pem ubuntu@<ip>


Conceptually:

Private key
     │
     │ proves you are authorized
     ↓
EC2 SSH server
     ↓
Access granted


Keep the private key private.

Don't commit it to GitHub.

Don't put it inside your repository.

9. Security Groups — The EC2 firewall

This is probably the most important networking concept to understand early.

Your EC2 machine might be running:

SSH       → port 22
HTTP      → port 80
HTTPS     → port 443
Node.js   → port 3000


But you don't necessarily want the entire internet to access everything.

A Security Group acts like a virtual firewall controlling network traffic to/from your EC2 instance.

For example:

Security Group

Inbound:
22   → SSH
80   → HTTP
443  → HTTPS


You might have:

Internet
   │
   ├── :22  ──→ SSH
   │
   ├── :80  ──→ Web server
   │
   └── :443 ──→ HTTPS


But:

Internet
   │
   └── :3000 ──→ ❌ blocked


if you haven't allowed port 3000.

So:

Security Group = network firewall rules for your instance.

10. Ports

This connects directly to the previous concept.

Imagine your EC2 server has an IP address:

203.0.113.10


Your Node application might listen on:

localhost:3000


That means your application is listening on port 3000.

For someone on the internet to reach it directly, you would need network access to that port.

For example:

Browser
   │
   │ http://203.0.113.10:3000
   ↓
Security Group
   │
   │ port 3000 allowed?
   ↓
EC2
   │
   ↓
Node.js :3000


But production setups often don't expose Node directly.

Instead:

Internet
   ↓
HTTPS :443
   ↓
Nginx
   ↓
Node.js :3000


We'll come back to that.

11. Public IP — How does the internet find my server?

Your EC2 instance can have network addresses.

A public IPv4 address allows communication over the public internet, subject to your networking/firewall configuration.

Conceptually:

Internet
    ↓
Public IP
    ↓
EC2


So you might access:

http://<public-ip>


and reach your web server.

One important distinction:

Public IP
     ↓
Internet-facing address

Private IP
     ↓
Address used inside AWS networking


You'll encounter both frequently.

12. VPC — The network containing your EC2

This is where AWS architecture starts getting bigger.

An EC2 instance doesn't just float around randomly in AWS.

It's placed inside a VPC (Virtual Private Cloud).

Think of a VPC as:

Your own virtual network inside AWS.

For example:

AWS
 │
 └── VPC
      │
      ├── Subnet
      │    └── EC2
      │
      └── Subnet
           └── Database


The VPC controls how resources communicate.

You can think of:

VPC
 ↓
Virtual network

Subnet
 ↓
A section of that network

EC2
 ↓
Computer inside the network

13. Subnets

A VPC contains subnets.

For example:

VPC: 10.0.0.0/16

    ├── Public subnet
    │      └── EC2
    │
    └── Private subnet
           └── Database


A simplified way to think about them:

Public subnet

Resources can be configured to have internet connectivity.

Internet
   ↓
Public subnet
   ↓
EC2

Private subnet

Typically used for resources that shouldn't be directly reachable from the public internet.

Internet
   ✕
   │
Private subnet
   ↓
Database


This separation is a major part of real-world AWS architecture.

14. A simple real-world architecture

Suppose you're hosting a web application.

You might eventually have:

                  Internet
                     │
                     ↓
              ┌─────────────┐
              │   EC2       │
              │             │
              │   Nginx     │
              │      ↓      │
              │   Node.js   │
              └──────┬──────┘
                     │
                     ↓
                Database


The EC2 machine handles your application.

The database might be something like Amazon RDS rather than running the database directly on EC2.

15. Nginx + Node.js

This is a common pattern worth understanding.

Your Node application might listen on:

localhost:3000


Nginx listens publicly on:

80 / 443


Then:

Browser
   │
   │ HTTPS
   ↓
Nginx :443
   │
   │ proxy
   ↓
Node.js :3000


Why?

Because Nginx can handle things such as:

HTTPS/TLS
domain routing
reverse proxying
static files
connection handling

while Node focuses on your application.

You don't need this architecture to learn EC2, but you'll see it frequently.

16. EC2 doesn't deploy your code automatically

This is an important distinction from GitHub Actions.

Suppose you have:

GitHub
   │
   └── your code


and:

AWS EC2
   │
   └── your server


They are separate systems.

Pushing to GitHub doesn't magically update EC2.

You need some deployment mechanism.

And this is where GitHub Actions + EC2 can work together.

17. GitHub Actions + EC2

You can create a pipeline like:

Developer
    │
    │ git push
    ↓
GitHub
    │
    ↓
GitHub Actions
    │
    ├── test
    ├── build
    └── deploy
            │
            ↓
          EC2
            │
            ↓
       Restart app


For example:

name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to EC2
        run: |
          ssh ...
          cd /var/www/my-app
          git pull
          npm ci
          npm run build
          sudo systemctl restart my-app


That's simplified, but conceptually:

GitHub Actions is the automation machine; EC2 is the machine running your application.

This distinction is extremely useful.

18. GitHub Actions vs EC2

Here's the comparison:

Concept	GitHub Actions	EC2
What is it?	Automation system	Virtual server
Main purpose	Run workflows	Run applications
Runs	Jobs/steps	Processes/services
Triggered by	GitHub events	You/startup/configuration
Example	npm test	Node server
Lifetime	Usually temporary runner	Can run continuously
Main idea	"Do this"	"Run this computer"

A typical setup might be:

             GitHub
                │
                │ push
                ↓
       GitHub Actions
                │
       ┌────────┴────────┐
       ↓                 ↓
     Tests             Deploy
                         │
                         ↓
                       EC2
                         │
                         ↓
                    Your website

19. The EC2 mental model

When you look at an EC2 setup, ask these questions:

1. What computer?
AMI


What operating system/template am I starting with?

2. How powerful?
Instance type


How much CPU/RAM/etc. does it have?

3. Where is it?
VPC
  ↓
Subnet


What network is it inside?

4. How do I access it?
SSH
Key pair


How do I log into the machine?

5. Who can connect?
Security Group


What network traffic is allowed?

6. Where are my files?
EBS


What disk/storage does the machine use?

7. How does my application run?

For example:

Node.js
Nginx
Docker
systemd
PM2


These are application/server-level concerns sitting on top of EC2.

20. Don't confuse AWS with EC2

This is another common beginner stumbling block.

AWS is the overall cloud platform.

It contains many services:

AWS
│
├── EC2       → virtual computers
├── S3        → object/file storage
├── RDS       → managed databases
├── Lambda    → serverless functions
├── VPC       → networking
├── IAM       → permissions/identity
├── CloudFront → CDN
└── Route 53  → DNS


So saying:

"I'm using AWS"

doesn't tell us what you're using.

Saying:

"I'm running my Node application on EC2"

is much more specific.

21. How all these concepts fit together

Imagine you want to host:

myapp.com


A simplified architecture could be:

                    USER
                     │
                     │ HTTPS
                     ↓
               ┌───────────┐
               │   DNS     │
               └─────┬─────┘
                     │
                     ↓
               ┌───────────┐
               │    VPC    │
               │           │
               │  Subnet   │
               │     │     │
               │     ↓     │
               │    EC2    │
               │     │     │
               │   Nginx   │
               │     │     │
               │  Node.js  │
               └─────┬─────┘
                     │
                     ↓
                  Database


And your development/deployment side:

Developer
    │
    │ git push
    ↓
 GitHub
    │
    ↓
GitHub Actions
    │
    │ deploy
    ↓
  EC2


So you can think of the entire system as:

GitHub stores my code → GitHub Actions tests/deploys it → EC2 runs it → networking makes it reachable → users access it.

The 7 concepts I'd learn next

If you're learning AWS/EC2 from scratch, I'd go in this order:

EC2 instance — the virtual computer
SSH + key pairs — how you access it
Security Groups — who can connect
Public/private IPs + ports — how networking works
VPC + subnets — where the computer lives
Nginx + Node.js — how a web app actually runs
GitHub Actions → EC2 deployment — how to automate releases

Once those click, concepts like IAM, load balancers, RDS, Route 53, S3, Docker, and auto scaling become much easier because you'll understand what problem each service is solving.