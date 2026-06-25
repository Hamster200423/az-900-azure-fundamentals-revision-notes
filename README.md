# az-900-azure-fundamentals-revision-notes
revision notes for an exam 
Benefits of cloud computing
VM= Virtual Machine
OS= Operating System
VPN = Virtual Private Network

Cost effective
Cloud computing is cost effective; YOU pay for the equipment need in a pay as you go model. 

No need to purchase hardware when you can add compute power to your VM

You can add and stop resources depending on if you need them or not

Scaling 

Horizontal scaling is when you deploy additional resources like VM’s, an example is to manage user traffic during peak hours. This method can be readjusted and can remove VM’s during times which see less traffic.
Vertical scaling is when you add more compute power (RAM, etc) to servers or any resources, it can be done automatically depending on how much data is on the CPU. 

Benefits of the cloud

You no longer need to deploy software patches or hardware setup everything is done automatically handled by azure.
Azure offers backups and disaster recovery plans

Cloud computing and Cybersecurity

Because everything is stored on the cloud your business has physical security, now a data centre handles your important resources and that location has security which is taken seriously as they are responsible for your data.

Digital security is another aspect of cloud computing. Your important files and resources are stored in the cloud, you can’t even access that file on a local computer, It must be connected to that specific server for it to work.

Cloud development models

Public cloud

Shares computing resources with other cloud user, this method is used for websites and message forums.

An advantage of this approach is that you pay for what you need and you are not responsible for the maintenance
However, there is some downsides like it is vulnerable to cyber-attacks.

Private Cloud

You have access to your resources but only to users in company if anyone else tries to connect they won’t be able to. This can be used for storing personal data on customers.
Advantage of this is that you can control who is allowed to enter this private cloud network.

Disadvantage is that you must purchase hardware to create a private cloud network.

Hybrid cloud

Combines public and private cloud, this can be used for creating a website which can be hosted on the public cloud but let’s say your backend has a database, you can be host on a private cloud.
Advantage of this system is that you can use older hardware and an older operating system which can save money.
Disadvantage is that it is expensive

Infrastructure as a service (IaaS), platform as a service (PaaS) and software as a service (SaaS)

3 categories of cloud computing.

Infrastructure as a service (LaaS)

You rent the hardware you will need

Computing infrastructure handled over the internet

Control over the hardware that runs your resources or VM’s

Advantages of this model is that you can migrate workloads, deploy test and manage backups

Platform as a service (PaaS)

Gives you an environment to testing building and creating software. Resources can be purchased as a pay as you go scheme. 
You can add authentication which adds an additional layer of security
Advantages of this service is you can reduce the amount of coding software developers will do and you can analyse data from the tools provided
Software as a service (SaaS)
Software is hosted and managed by YOU the customer paying for the services
Usually managed by a monthly subscription an example is Office 365
 

Azure basics
Azure is a service that allows you to:
Compute services you can deploy VM’s and resources
Database services you can create a database with or without SQL
Authentication services you can identify users
Storage services you can store loads of structured or unstructured data
Networking services you can connect to a database and host on a cloud
AI and machine learning you can analyse data and make predictions using your data
Azure resource manager
What is an azure resource?
An azure resource can be a VM, application or database, these resources are used for cloud architecture. 
Tagging
Tagging a resource helps you search and filter resources. A good way to group data together like separating financial resources away from developer resources.
A downside to this system is that a resource can be tagged 50 times
Resource locks
You can lock a resource to prevent edits (read only) or delete a resource. A read only resource only allows “http get request” perfect for creating a microblogging website.
Azure group resource
You can lock resources to switch off saving money from the azure subscription pay as you go.
Helps you organise resources
 
Management groups
An example of how an enterprise could use Microsoft azure. Azure can group multiple subscriptions together to work seamlessly like this.
 
Virtual machines
A VM is a LaaS (Infrastructure as a service) it’s just like a physical server. VM’s are good for;
1.	Full control over the OS
2.	You can run custom software
3.	Use custom hosting configuration
VM remove the need to buy physical servers and can adjust to demand through horizontal scaling which is adding more resources and VM’s to host your service and vertical scaling is adding more CPU power to increase traffic to your website.
Availability sets
Having multiple VM’s open during a maintenance period can help your application function during the maintenance.
Virtual machine scale sets
Let’s you create multiple VM’s with similar load evenly distributed. this can also be used during peak hours of the day to remove strain and low performance of your application through the cloud. And can be dynamically scaled back during times which are less busy.
Containers
An environment for running applications. It contains apps. A container is NOT A VM. A container doesn’t include an OS it has prebuilt libraries ready to work on the host OS which is running the container.
A container is a PaaS (Platform as a service) it is more lightweight than a standard VM and faster and can be used instead of VM’s for dynamically scaling applications.
The most optimized way to increase performance through horizontal scaling without adding more compute power.
App services
Used within web development to build and host effectively.
Mobile apps
Mobile backend as a service (MbaaS) is used by developers for;
Offline synchronisation, some websites allow you to preview the page if your connection is interrupted which is an offline version with limited features.
Broadcasting push notifications, useful for website which report the news
Azure marketplace
Azure has its own marketplace where you can download applications which are verified.
Database
There are multiple database types in azure
Azure Cosmos DB
An azure database that can be distributed globally and supports the file format. JSON
Useful for Applications that have changing data sets
Types of databases
Azure database MySQL = useful for creating websites with API’s
Azure database MariaDB = manage backend applications
Azure database PostgreSQL = manage users and permissions
SQL server on VM’s = allows you to host SQL databases on a VPN
Azure database MySQL
Relational database as a service (DaaS)
Based on Microsoft SQL database
Azure database migration service
Migrate an existing SQL server to azure
The service does all the steps for you
Networking
Optimize applications and improve scalability
Loosely coupled architecture 
This architecture method is how Azure operates behind the scenes.
Different services can be updated individually which also puts less resources on azure
N-tier architecture
Used to build loosely coupled architecture
Divides an application into tiers
Tiers are designed to be reuseable and simplify’ s the maintenance period 
 
Networking concept’s
Region
Choosing a region which is closer to your geographical location is crucial as it dictates how much you will be charged. E.g. picking a location like UK or Northern Europe to host your server.
Azure network
Allows you to group or isolate systems on your network (cybersecurity benefits)
Azure resources can communicate with each other over VPN’s, internet or on premise
Subnet
A virtual network can be divided into one or more subnets
Organize and secure your resources 
An example is that users can interact with the web tier, VM has a public and private IP address.
VPN gateway
Provides a secure connection between an azure virtual network and an on-premise location over the internet.
Network security group (NSA)
Control the traffic that flows through your virtual network
Load balances
 
Load balancer evenly distributes traffic on a network, perfect for SaaS applications. Effectively manage high traffic scenarios by having a high availability during maintenance periods.
Azure load balance
This is handled by Microsoft
Scenarios to use load balance: 
High volume of internet traffic 
Traffic generated by your employers on azure
Azure application gateway 
This is a load balancer designed for web applications this allows you to:
Keep a user session on the same backend server (good for optimization)
Web application firewall (WAB) is used to monitor attacks (added security)
DNS
DNS or Domain Named System is used to link names to IP addresses for easy organization



Shared responsibility model
Cloud computing is a shared responsibility of both the provider and customers
Physical security
Handled by Microsoft
Digital security
Handled by customer and Microsoft 
Cloud computing levels
 
Identity and access
Azure active directory
Azure AD is a cloud-based service it allows you to:
Authentication = like password resets, multi factor authentication or a custom banned password list and a lockout system
Single sign on = allows you to resume your progress when signed in
Business to business B2B identity services = manage guest users and external partners
Business to customer B2C identity service = control how users sign up, sign in and manage the level of access
Authentication and authorization 
Azure provides services to both through azure active directory
Single sign on
Allows one password to access all applications, allows users who are leaving an organisation to leave more easily, less hassle.
Multifactor authentication
An increased security measure which adds three additional ways to gain full authentication;
1.	Something you know = password or a security question
2.	Something you own = a mobile phone that allows tokens
3.	Or sometimes who you are = a face scan or fingerprint
Roles in azure
There are three categories; classic roles, azure roles and azure ad roles
Classic roles
Account administrator = 1 per azure account
Service administrator = 1 per azure subscription
Co-administrator = 200 per subscription
Role based access control
Also known as azure roles provide access management for azure resources
Set permissions to “read only” or “Contributor” 
 
Azure AD roles
Global administrator; user who signs up for azure AD tenant, can do anything 
Also User administrator, Billing administrator 

Encryption (azure vault keys)
Making data unreadable and unusable for unauthorized users
Encryption types
Symmetric encryption 
Uses the same key to encrypt and decrypt data
Desktop password manager applications encrypt your passwords with your key
Asymmetric encryption
Uses a public key and private key pair
Either key can encrypt but a single key cant decrypt its own encrypted data
To decrypt you need a paired key
Used in websites (http) and transport layer system (TLS) 
Ways of encryption
Encryption at rest
Data that has been stored physically like a server, hard drive etc. Ensures data is unreadable without decryption keys/secret
An example is if someone has a hard drive with encrypted data on it but doesn’t have access to encryption keys, that data is useless to him.
Aspects to encrypt are critical finical records, intellectual properties, personal data on customers, employee’s and even the keys used for encryption itself
Encryption in transit
Data activity moving from one location to another
Like through a private network or across the internet
This can be used to securely transfer data for application layer (http) or network layer (VPN)
Encryption on azure
Storage = Azure Storage Service Encryption
VM disks = Azure Disk Encryption
Databases = Transparent data encryption
Secrets = Azure Key Vault
Azure storage service encryption
Allows you to encrypt raw storage
Automatically encrypt’ s your data before going to other azure services
Azure disk encryption
Enables you to encrypt your windows and Linux IaaS virtual machine disks
Uses bit-locker on windows and dm-crypt on Linux to provide encryption for the OS and data disks
Integrated with azure key vault to help you manage disk encryption keys and secrets
Transparent data encryption
Protects azure SQL database (enabled by default)
Real time encryption and decryption for:
Database
Database backup’s
Transaction logs
Azure vault key
This vault key stores and manages data
Secrets = passwords, certificates, Application programming interfaces (API) and secrets
Key’s = create and control encryption keys used to encrypt data
Certificate = manage your public and private traffic
Azure certificates
Transport layer security (TLS)
Used for encryption of website data in transit
Uses certificates to encrypt and decrypt data
Types of certificates 
Attached to a cloud service, used for secure communications to and from a server
An example is using a certificate when deploying a website over the web as it can simulate an exposed HTTP endpoint. 
Azure policy
Following guidelines for IT resources. Each policy has rules for specific resources 
For example; cooperate standards, cost requirements, service level agreements, industry compliance frameworks
Identifying non-compliant issues
 
You can edit the resource properties
How to create a policy
1.	Create a policy definition 
2.	Assign a definition to the scope of resources
3.	View policy evaluation results
Policy definition
What to evaluate and what actions to take
An example is restricting the locations your organisation can use when deploying resources, this example below uses a .JSON file which is a file type used in cloud computing. This code allows only a specific size for the VM.
{
    "if": {
      "allOf": [
        {
          "field": "type",
          "equals": "Microsoft.Compute/virtualMachines"
        },
        {
          "not": {
            "field": "Microsoft.Compute/virtualMachines/sku.name",
            "in": "[parameters('listOfAllowedSKUs')]" // replacement token that will be filled in when the policy definition is applied to a scope
          }
        }
      ]
    },
    "then": {
      "effect": "Deny"
    }
  }
Policy effects 
You can create and update a resource through azure resource manager is analysed by azure policy
Deny = the resource fails to update or create due to the policy
Disabled = the policy rule is disabled which is used for testing
Append = adds more fields to the requested resource during updates or on creation (adding tags)
Audit = display a warning message in the activity log when evaluating a non-compliant resource. 
Policy scope
Determines what resources or grouping of resources the policy gets enforced on
Can be both management groups or resource groups
