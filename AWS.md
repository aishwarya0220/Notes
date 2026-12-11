cloud computing(delivery of computing services over the internet) platform or rather a self contained ecosyst; typically pay only for cloud services you use, helping you lower your operating costs, run your infrastructure more efficiently, and scale as your business needs change; 

users can access an EC2 instance online because AWS gives it a public IP address (and public DNS name) and routes internet traffic to it, whereas your PC at home sits behind a router and firewall with no public address by default; localhost is just a nickname for your own computer (127.0.0.1), which loops traffic back to the machine you are sitting at rather than sending it over the internet

- EC2: virtual computer we rent from aws; though services accessible via internet, actual computers are hosted in aws data centres; 

- launch an instance: Open EC2. Click Launch Instance. Give your instance a name. Select Ubuntu as the operating system. Choose an instance type (for example, a small instance suitable for learning). Create or select a key pair. Configure network settings. Launch the instance. configure the security group(expld later). attach ip(elastic vs dynamic expld later). install and set up docker using ssh. git clone the project from github on the sv. cr8 .env file and copy paste the data from local(can chmod 600 .env but not fully safe. better alternatives are aws secrets manager, etc). docker compose up -d --build and then test by opening http://<your-elastic-ip>/ and check logs using docker compose logs -f

# AWS security group:
 stateful virtual firewall(stateful firewall is a network security system that tracks the state of active network connections and decides whether to allow or block traffic based on the full context of a session. Instead of judging each data packet in isolation, it keeps a state table of open connections —recording details like IP addresses, ports, protocols, and connection status—so it knows whether incoming traffic is a valid reply or an unsolicited request) that controls incoming and outgoing network traffic for AWS resources; a newly created custom security group denies all inbound traffic and allows all outbound traffic by default; 
- Inbound rules: control incoming traffic to your AWS resource; all inbound traffic is blocked by default when create a new security group since it starts with zero rules; components to define are Protocol, Port Range, and Source(TCP on port 80 (HTTP) or 443 (HTTPS) from 0.0.0.0/0 (anywhere on the internet), TCP on port 22 (SSH for Linux))

- Outbound rules: control outgoing traffic leaving your resource; all outbound traffic allowed by default; can delete default open rule to only allow https; if allowed inbound traffic from a source, no need to set its outbound rules and automatically send webpage back to the user;

# Dynamic and static IP

- dynamic: automatically assigned; no idle charges unlike elastic; Unpredictable changes. Stopping and starting an instance assigns a completely new IP, breaking hardcoded endpoints, No failover control. If an instance crashes, you cannot move its IP to a healthy backup server

- elastic: Permanent endpoint. Ideal for DNS records, third-party firewall allowlists; can mask software or hardware failures by programmatically remapping the EIP to a standby instance; continuous billing even if instance stopped; EIP allocated in one region (e.g., ap-south-1 Mumbai) cannot be moved to another region; 

charges ipv4 but ipv6 is free on aws; why not all migrating to ipv6? IPv6 cannot talk directly to IPv4 without translation layers (like NAT64/DNS64). Because ~50% of the world still relies on IPv4, dropping IPv4 completely means cutting off half your potential users or third-party integrations

# Elastic block store(EBS): 

block storage service designed to attach to Amazon EC2 virtual servers. Think of an EBS volume like a virtual hard drive for your cloud server—your data stays intact even if the EC2 instance stops or restarts

# Amazon Machine Image (AMI)

is a pre-configured template used to launch virtual servers (EC2 instances) in AWS. Think of it like an installation disc or clone blueprint that bundles the operating system, application server, and pre-installed software needed to boot up a machine; i used ubuntu

# Process management

Basic process management keeps your application running in the background after you disconnect from your server, restarts it automatically if it crashes, and starts it back up when the server reboots; If you simply run an app from your terminal (like node app.js or python main.py), it will die the moment you close your SSH session. PM2 and systemd are the two most common tools used on Linux instances to prevent this; Normally, when you connect to a server via SSH and run an app, your SSH session is the parent process, and your app is the child process. When you close your terminal, the OS sends a SIGHUP (Hang Up) signal to the parent, which cascades down and kills all its children; differentiates b/w intentional shutdown(0) vs crash(1) by linux process signals and respawns accordingly
- systemd: is the very first process the Linux kernel starts when the server boots, and the last one to stop when it shuts down. Because it is never tied to an SSH session, any app it launches runs completely in the background
- pm2: works specifically well for node apps; spawns a background PM2 Daemon(background computer program that runs automatically without direct user control) that detaches itself from your terminal. Your app is then spawned as a child of that daemon, not your SSH session