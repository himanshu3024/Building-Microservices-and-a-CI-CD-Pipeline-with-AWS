# ☕ Building Microservices and CI/CD Pipeline with AWS

## 📋 Project Overview

This project demonstrates the transformation of a **monolithic coffee supplier application** into a modern **microservices architecture** with a fully automated **CI/CD pipeline** using AWS services. The solution improves scalability, reliability, and enables independent deployment of application components.

### 🎯 Business Context

A café corporation acquired a coffee supplier company running a monolithic application with reliability and performance issues. The goal was to modernize the infrastructure by:
- Breaking down the monolith into independent microservices
- Implementing automated deployment pipelines
- Enabling independent scaling of services
- Eliminating single points of failure
- Reducing deployment risks through blue/green deployment strategy

---

## 🏗️ Architecture

### High-Level Architecture
![Architecture Diagram](Phase%201/Building%20microservices%20and%20CI_CD%20Pipeline.drawio%20(1).png)

### Initial Scenario
![Scenario](Phase%201/scenario-one.png)

---

## 🛠️ Technologies & AWS Services Used

| Category | Services |
|----------|----------|
| **Compute** | Amazon ECS (Fargate), Amazon EC2, AWS Lambda |
| **Containers** | Docker, Amazon ECR |
| **Networking** | Application Load Balancer, VPC, Target Groups |
| **CI/CD** | AWS CodePipeline, AWS CodeDeploy, AWS CodeCommit |
| **Database** | Amazon RDS (MySQL) |
| **Development** | AWS Cloud9 IDE |
| **Monitoring** | Amazon CloudWatch |
| **Security** | IAM Roles, Security Groups |

---

## 🎨 Key Features

✅ **Microservices Architecture** - Separated monolithic app into customer and employee services  
✅ **Containerization** - Dockerized applications for portability and consistency  
✅ **Blue/Green Deployment** - Zero-downtime deployments with automatic rollback capability  
✅ **Auto-Scaling** - Independent scaling of microservices based on demand  
✅ **Automated CI/CD** - Git-triggered deployments with full automation  
✅ **Security** - IP-based access control and least-privilege IAM policies  

---

## 📊 Project Phases

<details>
<summary><strong>Phase 1: Planning the Design and Estimating Cost</strong></summary>

### Objective
Plan the architecture and estimate the cost of the proposed solution.

### Tasks Completed
- ✅ Created comprehensive architecture diagram
- ✅ Developed cost estimate using AWS Pricing Calculator
- ✅ Identified all required AWS services and resources

### Key Deliverables
- Architecture diagram showing all components and their relationships
- 12-month cost estimate for us-east-1 region
- Presentation slides documenting the design

### Screenshots
![Architecture Diagram](Phase%201/Building%20microservices%20and%20CI_CD%20Pipeline.drawio%20(1).png)

### Why This Matters
Planning before building prevents costly mistakes and ensures the solution meets all requirements within budget constraints.

</details>

<details>
<summary><strong>Phase 2: Analyzing the Infrastructure of the Monolithic Application</strong></summary>

### Objective
Understand the current monolithic application architecture and functionality before breaking it apart.

### Tasks Completed
- ✅ Verified monolithic application accessibility
- ✅ Tested application functionality (add, edit, delete suppliers)
- ✅ Analyzed URL paths and routing patterns
- ✅ Connected to RDS database and examined data structure
- ✅ Studied how the Node.js application runs on EC2

### Key Findings
- Application runs on port 80 using Node.js
- Uses MySQL database on Amazon RDS
- URL paths: `/suppliers`, `/supplier-add`, `/supplier-update/:id`
- Monolithic design creates single point of failure

### Screenshots & Explanations

#### Task 2.1: Verifying Monolithic Application
![Monolithic Web Server](Screenshots/Task%202.1-%20The%20Monolithic%20web%20server.png)
**What's happening:** Successfully accessed the monolithic coffee supplier web application running on EC2 instance using its public IPv4 address. This confirms the application is publicly accessible and operational before we begin the migration process.

#### Task 2.2: Testing Application Functionality
![Testing App](Screenshots/Task%202.2%20-%20Tested%20the%20monolithic%20app%20server%20by%20adding%20a%20supplier%20on%20the%20web%20app.png)
**What's happening:** Added a new supplier entry to the application to test full CRUD (Create, Read, Update, Delete) functionality. This ensures we understand all features that need to be preserved when splitting into microservices.

#### Task 2.3: Database Connectivity Analysis
![Database Connection](Screenshots/Task%202.3%20-%20Connected%20to%20MySQL%20Databse%20from%20App%20Server%20using%20the%20endpoint.png)
**What's happening:** Established connection to the RDS MySQL database from the MonolithicAppServer using the database endpoint. This verifies the backend data layer is functioning correctly and shows how the application communicates with its database.

#### Task 2.3: Verifying Data Persistence
![Database Content](Screenshots/Task%202.3%20-%20Showing%20the%20Databse%20with%20the%20name%20of%20supplier%20which%20I%20added%20on%20the%20web%20app.png)
**What's happening:** Queried the MySQL database to confirm the supplier entry I created through the web interface was successfully stored in the COFFEE database's suppliers table. This proves the full data flow from web UI to database.

#### Task 2.3: Application Runtime Analysis
![Application Analysis](Screenshots/Task%202.3-%20Analyzing%20how%20monolithic%20application%20runs.png)
**What's happening:** Used Linux commands (`lsof`, `ps`) to analyze how the Node.js application runs on the EC2 instance. Discovered it runs on port 80 using the node daemon, helping us understand the deployment architecture before containerization.

### Why This Matters
Understanding the existing system is crucial for successfully decomposing it into microservices without losing functionality.

</details>

<details>
<summary><strong>Phase 3: Creating a Development Environment and Git Repository</strong></summary>

### Objective
Set up a cloud-based development environment and version control system.

### Tasks Completed
- ✅ Created AWS Cloud9 IDE (t3.small instance)
- ✅ Configured SSH access and security settings
- ✅ Copied monolithic application source code to IDE
- ✅ Created directory structure for two microservices (customer & employee)
- ✅ Created CodeCommit repository named 'microservices'
- ✅ Initialized Git and pushed code to repository

### Architecture
![Directory Structure](Phases%20Arch%20Diagram/Task%203.3%20-%20Arch%20Diagram%20and%20Explanation.png)

### Screenshots & Explanations

#### Task 3.1: Setting Up Cloud Development Environment
![Cloud9 IDE](Screenshots/Task%203.1%20-%20Created%20an%20AWS%20Cloud9%20IDE%20as%20my%20work%20environment.png)
**What's happening:** Created a cloud-based development environment using AWS Cloud9 on a t3.small EC2 instance. This provides a browser-based IDE with built-in terminal, eliminating the need for local development setup and ensuring consistent environment across the team.

#### Task 3.2: Transferring Application Source Code
![Code Copy](Screenshots/Task%203.2%20-%20Copied%20the%20application%20code%20to%20my%20Cloud9%20IDE.png)
**What's happening:** Used SCP (Secure Copy Protocol) to transfer the Node.js application source code from the MonolithicAppServer to the Cloud9 environment. This gives us a working copy of the codebase that we can modify without affecting the running production application.

#### Task 3.3: Creating Microservices Directory Structure
![Directory Structure](Screenshots/Task%203.3%20-%20Created%20working%20directories%20with%20starter%20code%20for%20the%20two%20microservices.png)
**What's happening:** Organized the codebase into separate directories for 'customer' and 'employee' microservices. Each directory contains a complete copy of the original monolithic application, which we'll customize for specific functionality. This separation is the foundation of our microservices architecture.

#### Task 3.4: Creating Git Repository
![Git Repository](Screenshots/Task%203.4%20-%20Created%20a%20Git%20repository%20for%20the%20microservices%20code%20on%20CodeCommit.png)
**What's happening:** Created a new CodeCommit repository named 'microservices' to serve as our version control system. CodeCommit integrates seamlessly with other AWS services and will trigger our CI/CD pipeline when code changes are pushed.

#### Task 3.4: Initial Code Commit
![Code Pushed](Screenshots/Task%203.4%20-%20Code%20is%20now%20checked%20into%20the%20microservices%20repository%20in%20dev%20branch.png)
**What's happening:** Successfully pushed the initial codebase to the 'dev' branch in CodeCommit. The repository now contains two identical copies of the application code (in customer/ and employee/ directories), ready to be modified into distinct microservices.

#### Task 3.4: Git Configuration
![Git Configuration](Screenshots/Task%203.4%20-%20Pushed%20the%20code%20to%20CodeCommit%20and%20set%20the%20username%20and%20email.png)
**What's happening:** Configured Git client with username and email for proper commit attribution. This ensures all code changes are tracked with appropriate author information, essential for team collaboration and audit trails.

### Microservices Split Strategy

| Microservice | Purpose | Access Level | Primary Users |
|--------------|---------|--------------|---------------|
| **Customer** | View supplier information | Read-only | Café franchise managers |
| **Employee** | Manage supplier listings | Read-write | Corporate office employees |

### Why This Matters
A proper development environment with version control enables collaboration, tracks changes, and supports CI/CD automation.

</details>

<details>
<summary><strong>Phase 4: Configuring Microservices and Testing in Docker Containers</strong></summary>

### Objective
Transform the monolithic code into two independent microservices and containerize them using Docker.

### Tasks Completed
- ✅ Modified Cloud9 security group to allow ports 8080 and 8081
- ✅ Refactored customer microservice (removed write operations)
- ✅ Created Dockerfile for customer microservice
- ✅ Built and tested customer container on port 8080
- ✅ Refactored employee microservice (added `/admin/` path)
- ✅ Created Dockerfile for employee microservice
- ✅ Built and tested employee container on port 8081
- ✅ Verified both microservices work independently

### Docker Architecture
![Dockerfile Architecture](Phases%20Arch%20Diagram/Task%204.3%20-%20Dockerfile%20Architecture.png)

### Code Changes Made

**Customer Microservice:**
- Removed add, edit, delete functions
- Kept only read-only operations (`findAll`, `findOne`)
- Updated navigation to link to employee microservice
- Removed supplier management UI elements

**Employee Microservice:**
- Added `/admin/` prefix to all routes
- Maintained full CRUD operations
- Updated navigation to link back to customer service
- Modified page titles and branding

### Screenshots & Explanations

#### Task 4.1: Configuring Network Access for Testing
![Security Group](Screenshots/Task%204.1%20-%20Adjusted%20the%20AWS%20Cloud9%20instance%20security%20group%20settings.png)
**What's happening:** Modified the Cloud9 EC2 instance's security group to allow inbound TCP traffic on ports 8080 and 8081. This enables us to test both microservice containers simultaneously from our browser over the internet.

#### Task 4.1: Verifying Port Accessibility
![Port Verification](Screenshots/Task%204.1%20-%20Verified%20the%20port%208080%20and%208081%20in%20Cloud9%20Environment.png)
**What's happening:** Confirmed that ports 8080 and 8081 are open and accessible on the Cloud9 instance. This verification ensures our Docker containers will be reachable for testing before deploying to production.

#### Task 4.2: Refactoring Customer Microservice Code
![Customer Code](Screenshots/Task%204.2%20-%20Modified%20the%20source%20code%20of%20the%20customer%20microservice%20to%20remove%20the%20access%20of%20removing%20adding%20or%20updating%20suppliers.png)
**What's happening:** Removed write operations (add, edit, delete) from the customer microservice source code, leaving only read functions. This enforces the business requirement that café franchise managers should only view supplier information, not modify it.

#### Task 4.3: Building Docker Image
![Dockerfile Build](Screenshots/Task%204.3%20-%20Created%20the%20customer%20microservice%20Dockerfile%20and%20ran%20the%20build%20command.png)
**What's happening:** Created a Dockerfile for the customer microservice using Node.js 11 Alpine Linux as the base image, then built the Docker image. The build process installed dependencies and configured the container to run on port 8080.

#### Task 4.3: Testing Customer Container
![Customer Container](Screenshots/Task%204.3%20-%20Customer%20microservice%20is%20running%20in%20the%20container%20and%20working%20as%20intended.png)
**What's happening:** Successfully launched and tested the customer microservice container. The web interface shows the supplier list with NO add/edit buttons, confirming the read-only functionality is working correctly. The container is running on port 8080 and connecting to the RDS database.

#### Task 4.4: Refactoring Employee Microservice Code
![Employee Code](Screenshots/Task%204.4%20-%20Modified%20the%20source%20code%20of%20the%20employee%20microservice%20by%20adding%20admin%20page.png)
**What's happening:** Added `/admin/` prefix to all routes in the employee microservice. This URL path differentiation allows the load balancer to route administrative requests to the employee microservice and regular requests to the customer microservice.

#### Task 4.5: Testing Employee Container
![Employee Container](Screenshots/Task%204.5%20-%20Employee%20container%20web%20app%20ran%20on%20browser.png)
**What's happening:** Successfully deployed and tested the employee microservice container on port 8081. The interface shows full CRUD functionality with add and edit buttons visible, accessible via the `/admin/suppliers` path. This proves both microservices can run independently.

#### Task 4.6: Rebuilding for ECS Compatibility
![Container Rebuild](Screenshots/Task%204.6%20-%20Removed%20the%20container%2C%20and%20rebuild%20it%20with%20port%208080%20for%20ECS%20cluster%20compatibility.png)
**What's happening:** Stopped the employee test container and rebuilt the image to run on port 8080 (changed from 8081). When deployed to ECS, both microservices will run on 8080 within their own container namespaces, and the load balancer will handle external port mapping.

### Why This Matters
Containerization ensures consistency across environments and enables easy scaling. The microservices architecture allows independent development and deployment.

</details>

<details>
<summary><strong>Phase 5: Creating ECR Repositories, ECS Cluster, and Task Definitions</strong></summary>

### Objective
Set up container registry, serverless compute cluster, and deployment configurations.

### Tasks Completed
- ✅ Authenticated Docker client with Amazon ECR
- ✅ Created two ECR repositories (customer & employee)
- ✅ Set repository permissions
- ✅ Tagged and pushed Docker images to ECR
- ✅ Created serverless ECS Fargate cluster
- ✅ Created CodeCommit repository for deployment files
- ✅ Created task definition files for both microservices
- ✅ Registered task definitions with Amazon ECS
- ✅ Created AppSpec files for CodeDeploy

### Key Configurations

**Task Definitions:**
- CPU: 512 units
- Memory: 1024 MB
- Network Mode: awsvpc
- Compatibility: FARGATE
- Logging: CloudWatch Logs

**AppSpec Files:**
- Defined container name and port mappings
- Configured load balancer integration
- Set up placeholder for dynamic task definition updates

### Screenshots & Explanations

#### Task 5.1: Pushing Images to Container Registry
![ECR Repositories](Screenshots/Task%205.1%20-%20Docker%20Containers%20pushed%20on%20ECR%20Repositories.png)
**What's happening:** Successfully pushed both customer and employee Docker images to their respective Amazon ECR repositories. ECR provides secure, scalable container image storage with version control (using 'latest' tag). These images will be pulled by ECS when deploying containers.

#### Task 5.1: Configuring Repository Permissions
![ECR Permissions](Screenshots/Task%205.1%20-%20Set%20the%20JSON%20permission%20to%20allow%20actions%20on%20both%20ECR%20Repositories.png)
**What's happening:** Set JSON-based repository policies to allow all ECR actions. This ensures the ECS service and CodePipeline have necessary permissions to pull images, push new versions, and manage the container registry during automated deployments.

#### Task 5.2: Creating Serverless Cluster
![ECS Cluster](Screenshots/Task%205.2%20-%20Cluster%20Created%20Successfully.png)
**What's happening:** Created 'microservices-serverlesscluster' using AWS Fargate. This serverless compute engine eliminates the need to manage EC2 instances—AWS automatically provisions and scales the infrastructure based on our task definitions. Cost-effective and operationally efficient.

#### Task 5.3: Creating Deployment Repository
![Deployment Repo](Screenshots/Task%205.3%20-%20Created%20a%20new%20codecommit%20repo%20and%20a%20folder%20deployment.png)
**What's happening:** Created a second CodeCommit repository named 'deployment' to store ECS task definitions and CodeDeploy AppSpec files. Separating deployment configuration from application code follows infrastructure-as-code best practices and enables independent pipeline triggers.

#### Task 5.4: Registering Customer Task Definition
![Customer Task Definition](Screenshots/Task%205.4%20-%20Successfully%20created%20the%20customer%20microservice%20task%20definition.png)
**What's happening:** Registered the customer microservice task definition with Amazon ECS using a JSON specification file. This definition tells ECS how to run the container: which image to use, resource allocation (512 CPU units, 1024 MB memory), port mappings, and CloudWatch logging configuration.

#### Task 5.4: Registering Employee Task Definition  
![Employee Task Definition](Screenshots/Task%205.4%20-%20Successfully%20created%20the%20employee%20microservice%20task%20definition.png)
**What's happening:** Registered the employee microservice task definition with identical resource specifications as the customer service. Each task definition acts as a blueprint—ECS uses these templates to launch and manage containers consistently across deployments.

#### Task 5.5: Creating CodeDeploy Specifications
![AppSpec Files](Screenshots/Task%205.5%20-%20Created%20the%20customer%20and%20employee%20YAML%20files%20for%20deployment.png)
**What's happening:** Created AppSpec YAML files for both microservices. These files instruct CodeDeploy how to perform blue/green deployments: which container and port to use, how to connect to the load balancer, and the deployment lifecycle. Essential for automated, safe deployments.

#### Task 5.6: Version Controlling Deployment Files
![Code Commit](Screenshots/Task%205.6%20-%20Committed%20all%20the%20changes%20to%20CodeCommit.png)
**What's happening:** Pushed all task definition and AppSpec files to the deployment repository. Now our infrastructure configuration is version-controlled, auditable, and will automatically trigger the CI/CD pipeline when changes are made—true infrastructure as code.

### Why This Matters
ECR provides secure, scalable image storage. Fargate eliminates server management. Task definitions and AppSpec files enable automated, repeatable deployments.

</details>

<details>
<summary><strong>Phase 6: Creating Target Groups and Application Load Balancer</strong></summary>

### Objective
Set up intelligent traffic routing to direct requests to the appropriate microservice.

### Tasks Completed
- ✅ Created 4 target groups (2 per microservice for blue/green)
- ✅ Created security group for load balancer
- ✅ Created internet-facing Application Load Balancer
- ✅ Configured two listeners (HTTP:80 and HTTP:8080)
- ✅ Set up path-based routing rules
- ✅ Configured health checks for each target group

### Target Groups Configuration

| Target Group | Microservice | Health Check Path | Port |
|--------------|--------------|-------------------|------|
| customer-tg-one | Customer | / | 8080 |
| customer-tg-two | Customer | / | 8080 |
| employee-tg-one | Employee | /admin/suppliers | 8080 |
| employee-tg-two | Employee | /admin/suppliers | 8080 |

### Routing Rules

**HTTP:80 Listener:**
- Default: Forward to customer-tg-two
- Path `/admin/*`: Forward to employee-tg-two

**HTTP:8080 Listener:**
- Default: Forward to customer-tg-one
- Path `/admin/*`: Forward to employee-tg-one

### Screenshots & Explanations

#### Task 6.1: Creating Blue/Green Target Groups
![Target Groups](Screenshots/Task%206.1%20-%20Created%204%20Target%20Groups.png)
**What's happening:** Created four target groups (two per microservice) to support blue/green deployments. Each target group is configured for IP-based routing on port 8080. The "one" and "two" suffixes indicate blue and green environments—during deployment, traffic shifts between them for zero-downtime updates.

#### Task 6.2: Deploying Application Load Balancer
![Application Load Balancer](Screenshots/Task%206.2%20-%20Created%20Application%20load%20balancer.png)
**What's happening:** Created an internet-facing Application Load Balancer named 'microservicesLB' spanning two availability zones for high availability. This load balancer serves as the single entry point for all application traffic and intelligently routes requests to the appropriate microservice based on URL path.

#### Task 6.2: Configuring Path-Based Routing
![Listener Rules](Screenshots/Task%206.2%20-%20Added%20a%20new%20rule%20in%20listener%20http%2080.png)
**What's happening:** Configured listener rules for HTTP:80 with path-based routing logic. Default traffic goes to the customer microservice, while requests with `/admin/*` path are routed to the employee microservice. This URL-based routing enables a single load balancer to serve multiple microservices effectively.

### Why This Matters
The load balancer provides a single entry point while intelligently routing traffic based on URL paths. Multiple target groups enable blue/green deployments.

</details>

<details>
<summary><strong>Phase 7: Creating Amazon ECS Services</strong></summary>

### Objective
Deploy microservices to the ECS cluster with CodeDeploy integration.

### Tasks Completed
- ✅ Created customer microservice ECS service
- ✅ Created employee microservice ECS service
- ✅ Configured services for blue/green deployment
- ✅ Integrated services with load balancer target groups
- ✅ Set up networking in VPC public subnets
- ✅ Configured desired task count

### Service Configurations

**Customer Microservice:**
- Service Name: customer-microservice
- Launch Type: FARGATE
- Desired Count: 1
- Deployment Controller: CODE_DEPLOY
- Target Group: customer-tg-two

**Employee Microservice:**
- Service Name: employee-microservice
- Launch Type: FARGATE
- Desired Count: 1
- Deployment Controller: CODE_DEPLOY
- Target Group: employee-tg-two

### Screenshots & Explanations

#### Task 7.1: Creating Customer ECS Service
![Customer Service](Screenshots/Task%207.1%20-%20Created%20the%20ECS%20service%20for%20the%20customer%20microservice.png)
**What's happening:** Created the ECS service for the customer microservice using AWS Fargate launch type with CODE_DEPLOY deployment controller. This service maintains the desired count of running containers, automatically replaces failed tasks, and integrates with the load balancer's customer-tg-two target group for blue/green deployments.

#### Task 7.2: Creating Employee ECS Service
![Employee Service](Screenshots/Task%207.2%20-%20Created%20the%20Amazon%20ECS%20service%20for%20the%20employee%20microservice.png)
**What's happening:** Created the ECS service for the employee microservice with identical configuration to the customer service but pointing to employee-tg-two target group. Now both microservices are deployed as independent services that can be scaled, updated, and managed separately—the core benefit of microservices architecture.

### Why This Matters
ECS services maintain the desired number of tasks and integrate with load balancers. CodeDeploy controller enables automated blue/green deployments.

</details>

<details>
<summary><strong>Phase 8: Configuring CodeDeploy and CodePipeline</strong></summary>

### Objective
Build fully automated CI/CD pipelines for both microservices.

### Tasks Completed
- ✅ Created CodeDeploy application
- ✅ Created deployment groups for both microservices
- ✅ Built customer microservice pipeline
- ✅ Built employee microservice pipeline
- ✅ Configured dual source (CodeCommit + ECR)
- ✅ Tested both pipelines successfully
- ✅ Verified blue/green deployment process

### Pipeline Architecture
![Pipeline Diagram](Phases%20Arch%20Diagram/Phase%208%20-%20Pipeline%20Diagram.png)

### Pipeline Configuration

**Customer Pipeline:**
- Sources: CodeCommit (deployment repo) + ECR (customer image)
- Deploy: ECS Blue/Green via CodeDeploy
- Trigger: Git push or new Docker image

**Employee Pipeline:**
- Sources: CodeCommit (deployment repo) + ECR (employee image)
- Deploy: ECS Blue/Green via CodeDeploy
- Trigger: Git push or new Docker image

### Deployment Strategy
- **Blue Environment**: Current production version
- **Green Environment**: New version being deployed
- **Traffic Shift**: Immediate reroute after health checks pass
- **Rollback**: Automatic if deployment fails
- **Termination**: Original tasks terminated after 5 minutes

### Screenshots & Explanations

#### Task 8.1: Creating CodeDeploy Infrastructure
![CodeDeploy Application](Screenshots/Task%208.1%20-%20Created%20the%20Code%20Deploy%20Application%20with%202%20deployment%20groups%20for%20each%20microservice.png)
**What's happening:** Created a CodeDeploy application with two deployment groups (microservices-customer and microservices-employee). Each deployment group defines how to perform blue/green deployments: which ECS service to update, which load balancer and target groups to use, and the rollback configuration (5-minute wait before terminating old tasks).

#### Task 8.3: Successful Pipeline Execution
![Pipeline Test](Screenshots/Task%208.3%20-%20Tested%20thepipeline%20successfully.png)
**What's happening:** Successfully tested the complete CI/CD pipeline for the customer microservice. The pipeline automatically pulled configuration from CodeCommit and the Docker image from ECR, then deployed to ECS using blue/green strategy. All stages completed successfully, proving the automation works end-to-end.

#### Task 8.3: Monitoring Deployment Lifecycle
![Deployment Lifecycle](Screenshots/Task%208.3%20-%20Observed%20the%20deployment%20lifecycle%20events.png)
**What's happening:** Observed CodeDeploy executing the blue/green deployment lifecycle: provision new task set (green environment), register with target group, run health checks, reroute traffic from old to new, wait period for stability, then terminate original tasks. All five lifecycle events succeeded, confirming zero-downtime deployment.

#### Task 8.3: Verifying Running Containers
![Running Tasks](Screenshots/Task%208.3%20-%20Observed%20the%20running%20tasks%20in%20the%20Amazon%20ECS%20console.png)
**What's happening:** Checked the ECS console to see actual running tasks (containers) for the customer microservice. The service successfully launched containers in Fargate, assigned them IP addresses, and connected them to the load balancer target group. Container status shows RUNNING with healthy state.

#### Task 8.3: Testing via Load Balancer
![Load Balancer Test](Screenshots/Task%208.3%20-%20Load%20Balancer%20DNS%20Test%20in%20browser.png)
**What's happening:** Accessed the customer microservice through the load balancer's DNS name. The application loads correctly with the read-only supplier list, confirming the entire stack is working: load balancer → target group → ECS service → Fargate task → application container → RDS database. End-to-end success!

#### Task 8.4: Building Employee Pipeline
![Employee Pipeline](Screenshots/Task%208.4%20-%20Created%20employee%20microservice%20pipeline.png)
**What's happening:** Created the second CI/CD pipeline for the employee microservice with identical structure to the customer pipeline but configured for the employee deployment group and ECR repository. Now both microservices have independent, automated deployment pipelines—changes to either can be deployed without affecting the other.

#### Task 8.5: Testing Employee Deployment
![Employee Website](Screenshots/Task%208.5%20-%20Tested%20the%20employee%20website%20using%20Load%20Balancer%20DNS.png)
**What's happening:** Verified the employee microservice is accessible via the load balancer using the `/admin/suppliers` path. The interface shows full CRUD functionality with add and edit buttons, while the customer service remains read-only. Both microservices are now independently deployed and functioning through the same load balancer.

### Why This Matters
Automated pipelines eliminate manual deployment errors, reduce deployment time, and enable frequent releases with confidence.

</details>

<details>
<summary><strong>Phase 9: Adjusting Microservices and Scaling</strong></summary>

### Objective
Demonstrate the power of microservices architecture through security enhancements, UI updates, and independent scaling.

### Tasks Completed
- ✅ Implemented IP-based access control for employee microservice
- ✅ Modified employee UI (changed navbar color)
- ✅ Pushed updated Docker image to ECR
- ✅ Verified automatic pipeline trigger and deployment
- ✅ Tested access restrictions
- ✅ Scaled customer microservice from 1 to 3 tasks

### Security Enhancement
Configured load balancer rules to restrict employee microservice access:
- Added source IP condition to listener rules
- Only specified IP address can access `/admin/*` paths
- Other users receive 404 error
- Demonstrates fine-grained access control

### UI Update
Changed employee microservice navigation bar:
- From: Dark theme (`navbar-dark bg-dark`)
- To: Light theme (`navbar-light bg-light`)
- Pipeline automatically detected change and deployed
- Customer microservice unchanged (independent deployment)

### Scaling Demonstration
Scaled customer microservice independently:
- Original: 1 task
- Scaled to: 3 tasks
- Employee microservice: Unaffected
- Demonstrates independent resource allocation

### Screenshots & Explanations

#### Task 9.1: Implementing IP-Based Access Control (HTTP:80)
![HTTP:80 Access Control](Screenshots/Task%209.1%20-%20Limit%20access%20to%20the%20employee%20microservice%20for%20HTTP80%20Listener.png)
**What's happening:** Added source IP address restriction to the HTTP:80 listener rule for `/admin/*` paths. Now only requests from my specific IP address can access the employee microservice. This demonstrates fine-grained security controls—customers can still access the customer microservice, but employee functions are IP-restricted.

#### Task 9.1: Implementing IP-Based Access Control (HTTP:8080)
![HTTP:8080 Access Control](Screenshots/Task%209.1%20-%20Limit%20access%20to%20the%20employee%20microservice%20for%20HTTP8080%20Listener.png)
**What's happening:** Applied the same IP restriction to the HTTP:8080 listener for blue/green deployment testing. Both production (port 80) and testing (port 8080) environments now have consistent security policies. Requests from unauthorized IPs receive a 404 error instead of exposing the admin interface.

#### Task 9.2: Automated Deployment Triggered by Image Update
![Image Push](Screenshots/Task%209.2%20-%20Adjusted%20the%20UI%20for%20the%20employee%20microservice%20and%20pushed%20the%20updated%20image%20to%20Amazon%20ECR.png)
**What's happening:** Modified the employee microservice UI (changed navbar from dark to light theme), rebuilt the Docker image, and pushed to ECR. Within minutes, CodePipeline automatically detected the new image and triggered the deployment pipeline—no manual intervention required. This demonstrates true continuous deployment.

#### Task 9.3: Pipeline Auto-Execution Confirmation
![Pipeline Execution](Screenshots/Task%209.3%20-%20Confirmed%20that%20the%20employee%20pipeline%20ran%20and%20the%20microservice%20was%20updated.png)
**What's happening:** The update-employee-microservice pipeline automatically executed when it detected the new Docker image in ECR. The pipeline pulled the updated image and deployment configurations, then CodeDeploy performed a blue/green deployment to ECS. Complete automation from code change to production deployment.

#### Task 9.4: Verifying UI Update in Production
![Updated UI](Screenshots/Task%209.4%20-%20The%20new%20color%20was%20updated%20after%20pipeline%20ran.png)
**What's happening:** Confirmed the UI change is live in production—the employee microservice now displays a light-colored navbar instead of dark. Critically, the customer microservice remains unchanged with its dark navbar. This proves microservices can be updated independently without affecting other services—a key advantage over monolithic architecture.

#### Task 9.5: Independent Scaling Demonstration
![Scaling](Screenshots/Task%209.5%20-%20Scaled%20the%20customer%20microservice.png)
**What's happening:** Scaled the customer microservice from 1 to 3 running tasks using a simple AWS CLI command. ECS automatically launched two additional containers to meet the desired count. The employee microservice remained at 1 task—unaffected by the customer service scaling. This demonstrates independent resource allocation based on actual demand per microservice.

### Why This Matters
This phase demonstrates real-world benefits: independent deployment, fine-grained security, and elastic scaling based on actual demand.

</details>

---

## 🎓 Key Learnings

### Technical Skills Developed
- **Containerization**: Dockerizing Node.js applications with proper configuration
- **Microservices Design**: Breaking monoliths into independently deployable services
- **Infrastructure as Code**: Using JSON/YAML for repeatable deployments
- **CI/CD Pipeline Design**: Building automated deployment workflows
- **Load Balancing**: Implementing path-based routing and blue/green deployments
- **Cloud Architecture**: Designing scalable, resilient AWS solutions

### Best Practices Implemented
- ✅ Version control for all code and configuration
- ✅ Blue/green deployment for zero-downtime updates
- ✅ Health checks and automated rollback
- ✅ Least privilege IAM policies
- ✅ Separate environments for testing and production
- ✅ Comprehensive logging with CloudWatch

---

## 📈 Results & Benefits

### Before (Monolithic Architecture)
- ❌ Single point of failure
- ❌ Difficult to scale specific features
- ❌ Manual deployment process
- ❌ High deployment risk
- ❌ Slow release cycles

### After (Microservices Architecture)
- ✅ Isolated failures don't affect entire application
- ✅ Independent scaling based on demand
- ✅ Automated deployment with git push
- ✅ Zero-downtime deployments
- ✅ Rapid, safe iterations

### Measurable Improvements
- **Deployment Time**: Reduced from manual process to <10 minutes automated
- **Downtime**: Eliminated through blue/green deployment
- **Scalability**: Can now scale customer service independently
- **Reliability**: Failure isolation prevents cascading issues
- **Security**: Granular access control per microservice

---

## 🔐 Security Considerations

- **Network Security**: Security groups with minimal port exposure
- **Access Control**: IP-based restrictions for sensitive operations
- **IAM Roles**: Least privilege principle for all services
- **Container Security**: Images scanned and stored in private ECR
- **Database Security**: RDS in private subnet with security group
- **Secrets Management**: Environment variables for sensitive data

---

## 💰 Cost Optimization

- **Fargate**: Pay only for compute resources used
- **Auto-scaling**: Automatically adjust capacity
- **Serverless Architecture**: No idle EC2 instances
- **Blue/Green**: Old tasks terminated after 5 minutes
- **Container Efficiency**: Minimal resource allocation per task

---


---

## 📚 Documentation & Resources

### AWS Services Documentation
- [Amazon ECS](https://docs.aws.amazon.com/ecs/)
- [AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/)
- [AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/)
- [Amazon ECR](https://docs.aws.amazon.com/ecr/)

### Project Files
- Architecture Diagrams: `/Phases Arch Diagram/`
- Screenshots: `/Screenshots/`
- Source Code: `microservices` CodeCommit repository
- Deployment Files: `deployment` CodeCommit repository

---

## 👨‍💻 Developer Notes

### Prerequisites for Replication
- AWS Account with appropriate permissions
- Basic understanding of Docker
- Familiarity with Git
- Node.js knowledge helpful
- AWS CLI configured



### Docker Commands Reference
```bash
# Build image
docker build --tag <microservice-name> .

# Run container
docker run -d --name <container-name> -p 8080:8080 \
  -e APP_DB_HOST="<db-endpoint>" <image-name>

# Push to ECR
docker tag <image>:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/<repo>:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/<repo>:latest
```

---

## 📞 Contact & Support

For questions about this project or AWS architecture design:
- Review the detailed phase documentation above
- Check AWS documentation links
- Examine the screenshots for visual reference

---

## 📄 License

This project was completed as part of AWS Academy curriculum by Himanshu Gandhi.

---

## 🙏 Acknowledgments

- AWS Academy for providing the learning environment
- The café corporation scenario for realistic business context
- AWS documentation and community resources

---

<div align="center">

**Built with ☕ and ☁️**


</div>