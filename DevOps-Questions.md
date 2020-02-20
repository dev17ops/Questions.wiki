#### What is DevOps?
> DevOps is set of tools, practices, philosophies that focuses on faster and frequent delivery of applications.

#### What are the benefits of DevOps? What it can help us to achieve?
> Increase Productivity of Dev teams
  Better Collaboration
  Faster and smoother code delivery
  Improved Processes

#### What are the anti-patterns of DevOps?
> Anti-Pattern 1: DevOps Is Merely Merging Development and Operations Teams  
  Anti-Pattern 2: Agile and DevOps Are the Same
  Anti-Pattern 3: DevOps Is All About the Tools
  Anti-Pattern 4: You Need a Dedicated DevOps Team
  Anti-Pattern 5: DevOps Is Only About Automation
  Anti-Pattern 6: DevOps and Security Are Foes
  Anti-Pattern 7: DevOps Gets Rid of Operations
  Anti-Pattern 8: DevOps Isn’t Feasible with Legacy Systems

#### What is Continuous Integration?
> Continuous Integration (CI) is a development practice where developers integrate code into a shared repository frequently, preferably several times a day. Each integration can then be verified by an automated build and automated tests. While automated testing is not strictly part of CI it is typically implied.

> One of the key benefits of integrating regularly is that you can detect errors quickly and locate them more easily. As each change introduced is typically small, pinpointing the specific change that introduced a defect can be done quickly.

#### Whats is Continuous Delivery? 
> is an extension of continuous integration to make sure that you can release new changes to your customers quickly in a sustainable way. This means that on top of having automated your testing, you also have automated your release process and you can deploy your application at any point of time by clicking on a button. 
In theory, with continuous delivery, you can decide to release daily, weekly, fortnightly, or whatever suits your business requirements. 

#### What is Continuous Deployment? 
> Continuous deployment goes one step further than continuous delivery. With this practice, every change that passes all stages of your production pipeline is released to your customers. There's no human intervention, and only a failed test will prevent a new change to be deployed to production.
Continuous deployment is an excellent way to accelerate the feedback loop with your customers and take pressure off the team as there isn't a Release Day anymore
continuous deployment is like continuous delivery, except that releases happen automatically.

#### Explain mutable vs. immutable infrastructure
> The word “mutable” means “liable to change,” which makes the term “mutable infrastructure” a very apt one. Mutable infrastructure is IT server infrastructure that is capable of being modified and updated in-place on a regular basis. The changes are applied on top of the existing infrastructure and over time the infrastructure builds up a history of changes. Ansible, Puppet and Chef are examples of tools which follow mutable infrastructure paradigm.


> An immutable infrastructure is another infrastructure paradigm in which servers are never modified after they’re deployed. If something needs to be updated, fixed, or modified in any way, new servers built from a common image with the appropriate changes are provisioned to replace the old ones. After they’re validated, they’re put into use and the old ones are decommissioned.
The benefits of an immutable infrastructure include more consistency and reliability in your infrastructure and a simpler, more predictable deployment process
eg: Terraform

#### What ways are you familiar with to deliver a software? What are the advantages and disadvantages of each method?
> Archive
> Package
> Docker images

#### What is open source? 
> The term open source refers to something people can modify and share because its design is publicly accessible.
Open source software is software with source code that anyone can inspect, modify, and enhance.

#### What's the difference between Stateful and Stateless server? 



