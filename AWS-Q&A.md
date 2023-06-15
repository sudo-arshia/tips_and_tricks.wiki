## 1. Foundations of High Availability

### Question 1 of 7
**Most of your data is in a VPC in one of the western regions, and you want to route most of your traffic there as well. What is the best routing option for this scenario?**

Weighted round robin routing
Latency-based routing
Data-based routing
Geolocation routing
Correct answer: Weighted round robin routing

This option allows administrators to specify where the majority of traffic goes, so they can have more or less weight for each system.

### Question 2 of 7
**There are some new people in your organization who are unfamiliar with Elastic IP addresses. You would like to explain a few points on it. What are some valid points on Elastic IP addresses in AWS?**

They have static public IP, can be moved from one EC2 to another, and the scope is available to all AWS regions.
They have dynamic public IP, unlimited use when associated with a running EC2 instance, and the scope is available to all AWS regions.
They have dynamic public IP, unlimited use when associated with a running EC2 instance, and the scope is limited to an individual AWS region.
They have static public IP, can be moved from one EC2 to another, and the scope is limited to an individual AWS region.
Correct answer: They have static public IP, can be moved from one EC2 to another, and the scope is limited to an individual AWS region.

These are valid points concerning Elastic IP addresses. Also, if not associated with the running EC2 instance, there is an hourly fee.

### Question 3 of 7
**You create a health check and move to the advanced configuration section to specify the request interval. Which request interval setting should you use so the end interval is hit once per second?**

Standard
Second
Fast
End
Correct answer: Second

When you choose an interval of 10 seconds, the endpoint will receive a request more than once per second.

### Question 4 of 7
**Your system owner wants high availability and understands there are costs associated with it. Which term is used to discuss the costs associated with systems as the availability increases?**

Number of nines
Net profits
Exponentially increasing
Cost-based analysis
Correct answer: Number of nines

The term "number of nines" stems from the decrease of downtime per year as the number and costs increase.

### Question 5 of 7
**Your system spans multiple regions, and now you need to incorporate high availability into the design. What component is instrumental to your endeavor?**

You should configure the CLI using the AWS load tool to redirect traffic when needed.
You should use Route 53.
You should run the Network Load Manager.
You should use an Elastic Load Balancer.
Correct answer: You should use Route 53.

Route53 can be configured to dynamically reroute traffic to overcome component failure.

### Question 6 of 7
**There are some great availability components you want to implement, including auto scaling. Why should you implement auto scaling?**

To easily scale or maintain a given number of instances
It allows automatic fault tolerance reports to be sent to administrators for further examination.
You can easily upgrade your capacity by issuing several CLI commands once the demands are exceeded.
You can install other AWS services to deal with high availability traffic and thus reroute it to other regions.
Correct answer: To easily scale or maintain a given number of instances

Auto scaling is a great way to have the EC2 services change when needed.

### Question 7 of 7
**You want to ensure the Route 53 Health Checks are what you need. What are the three components that can be monitored using health checks?**

Health alarms, calculated alarms, and CloudWatch alarms
Breakpoints, calculated health checks, and CloudWatch services
Startpoints, endpoints, and CloudWatch alarms
Endpoints, calculated health checks, and CloudWatch alarms
Correct answer: Endpoints, calculated health checks, and CloudWatch alarms

All three of these checks can be produced using the Route 53 domain management health checks.

## 2. Compute Tools for High Availability

### Question 1 of 19
*You configure an application load balancer and complete step one, defining the name, IP, and tags. You need to define the load balancer protocol. What choices are in the Application Load Balancer Protocol?**

The choices available for the Application Load Balancer Protocol are:
- TCP/IP
- SSL
- HTTP/HTTPS

HTTP/HTTPS are the protocols available at the Application Load Balancer level, which operate at OSI Layer 7. These protocols can be selected to handle traffic routing based on application-level information, such as HTTP headers or request data.

### Question 2 of 19
**Your targets within the target group are showing as healthy, but you need to verify it. How can you verify the targets are functioning correctly?**

To verify that the targets within the target group are functioning correctly, you can copy the DNS name from the load balancer section and paste it into a browser. This allows you to test if the webpage or application associated with the target group loads correctly. By accessing the application through the load balancer's DNS name, you can ensure that the targets are properly serving traffic and responding as expected.

### Question 3 of 19
**After reviewing the load balancers, you want to implement one that supports routing both layer 4 and layer 7 traffic. Which option makes the most sense in this case?**

The option that makes the most sense in this case is the classic load balancer. The classic load balancer is capable of supporting both layer 4 (transport layer) and layer 7 (application layer) traffic. It can distribute traffic based on IP addresses (layer 4) as well as route traffic based on application-level information, such as HTTP headers or request data (layer 7).

### Question 4 of 19
**You want to create a target group for an application deployed across EC2 instances. Upon creation, which option would you use to register the targets?**

When creating a target group for an application deployed across EC2 instances, you would use the "Instance" option to register the targets. This option allows you to specify the EC2 instances that should be part of the target group. By selecting the instances, you can associate them with the target group and the load balancer will distribute traffic to these instances based on the configured routing rules.

### Question 5 of 19
**You want to version launch templates within AWS. How will you accomplish this when creating them?**

To version launch templates within AWS, you can provide a unique template version description while keeping the same launch template name. By adding a version description, you can differentiate between different versions of the launch template and provide context for the changes made in each version. This allows you to manage and track different versions of the launch template over time.

### Question 6 of 19
**In order to ensure your capacity never drops below a certain threshold, what parameter do you need to configure within auto scaling?**

To ensure that your capacity never drops below a certain threshold, you need to configure the "minimum" parameter within auto scaling. The "minimum" parameter specifies the lowest number of instances that should be maintained by the auto scaling group (ASG). By setting the minimum value, you ensure that the ASG always maintains at least the specified number of instances, even during scaling activities or resource fluctuations.

### Question 7 of 19
**Auto scaling is being used in your configuration, along with spot instances. Why would you use spot instances?**

Spot instances are used in conjunction with auto scaling to reduce overall compute costs. By using spot instances, you can allocate EC2 instances based on nonpeak times or excess capacity within the AWS infrastructure. Spot instances are generally priced lower than on-demand instances,

 making them a cost-effective choice for certain workloads. By leveraging spot instances in your auto scaling configuration, you can optimize cost savings while maintaining scalability and availability.

### Question 8 of 19
**Once you enter a name and purchasing option, why might you need to specify an IAM role?**

When entering a name and purchasing option for an AWS resource, you might need to specify an IAM role in order to allow the instance(s) associated with that resource to access EC2 services without embedded credentials. IAM roles provide a secure way to grant permissions to AWS resources without the need for explicit access keys or passwords. By assigning an IAM role to an instance, you can define the necessary permissions and policies that govern the instance's access to other AWS services, ensuring secure and seamless integration between resources.

### Question 9 of 19
**You want to implement load balancing and be familiar with all three options. What are the three load balancing options?**

The three load balancing options in AWS are:
- Application Load Balancer
- Network Load Balancer
- Classic Load Balancer

These load balancer options cater to different needs and use cases. The Application Load Balancer operates at the application layer (Layer 7) and is ideal for distributing traffic to multiple applications or microservices. The Network Load Balancer operates at the transport layer (Layer 4) and is designed for handling high network traffic volumes with low latency. The Classic Load Balancer provides basic load balancing across multiple instances and can work with both Layer 4 and Layer 7 traffic.

### Question 10 of 19
**In the video presentation, one requirement is to reduce the number of running instances by three if the CPU is under 20 percent below position. How is this done?**

To reduce the number of running instances by three if the CPU is under 20 percent below position, you need to set the condition to "Lower" when it reaches 20 percent. By configuring a scaling policy with the "Lower" condition based on CPU utilization, you can define the threshold at which the auto scaling group should decrease the number of running instances. In this case, when the CPU utilization goes below 20 percent, the scaling policy will trigger the termination of three instances, effectively reducing the capacity.

### Question 11 of 19
**When creating a condition and specifying the group-level stickiness, why should it be enabled?**

When creating a condition and specifying the group-level stickiness, it should be enabled in order to have traffic from the specified path go to the specified target group. Group-level stickiness ensures that requests from a particular user or client are consistently routed to the same target within the target group. By enabling this feature, you can maintain session persistence and provide a better user experience by directing subsequent requests from the same client to the same target instance.

### Question 12 of 19
**You want to specify a CPU user target of 70 percent. Where is this done?**

To specify a CPU utilization target of 70 percent, you can configure it within a target tracking policy. The target tracking policy is used in auto scaling to automatically adjust the number of instances based on a specific metric, such as CPU utilization. By defining a target tracking policy and setting the target value to 70 percent for CPU utilization, the auto scaling group will continuously monitor the CPU usage and scale the instances up or down to maintain the desired target utilization level.

### Question 13 of 19
**You want to create a CloudWatch metric for CPU utilization. Which metric should you select?**

To create a CloudWatch metric for CPU utilization, you should select the "EC2" metric. The EC2 metric category contains various metrics related to EC2 instances, including CPU utilization. By selecting the CPU utilization metric under the EC2 category, you can set up monitoring and alarms based on CPU utilization to track the performance and health of your instances.

### Question 14 of 

19
**Once you get the instance ID of the instance you just created, what should be the next step to keep track of it for cost allocation and identification purposes?**

After obtaining the instance ID of the newly created instance, the next step to keep track of it for cost allocation and identification purposes is to create a name using the "create-tags" command. By assigning a human-readable tag to the instance, you can provide meaningful metadata that helps identify and categorize the instance for organizational and cost allocation purposes. Tags can be used to group resources, apply access control policies, and generate billing reports, making them valuable for managing and organizing instances within an AWS environment.

### Question 15 of 19
**You want to trigger scale-out events. Which option should you select?**

To trigger scale-out events, you should select the "Automatic scaling" option. Automatic scaling allows you to define scaling policies based on various metrics, such as CPU utilization or request count, and automatically adjust the number of instances in an auto scaling group. By configuring appropriate scaling policies and thresholds, you can ensure that when the defined metrics exceed certain levels, the auto scaling group scales out by adding more instances to handle the increased demand.

### Question 16 of 19
**You want to take advantage of snapshots and get all of the data on a hard disk. After which step should you take the initial snapshot?**

To take advantage of snapshots and capture all the data on a hard disk, you should take the initial snapshot after validating the initial configuration of a server. Once you have configured the server with the necessary software and settings, you can create an initial snapshot of the server's storage volume(s). This initial snapshot serves as a baseline image that captures the entire data on the disk, allowing you to restore or create new instances from this snapshot in the future.

### Question 17 of 19
**As you create an AWS instance, you need the --count parameter specified. What does this specify?**

When creating an AWS instance, the `--count` parameter specifies the number of instances to start. By setting the `--count` value to a specific number, you can define how many instances should be launched simultaneously. This parameter is useful when you need to start multiple instances as part of your deployment or scaling requirements.

### Question 18 of 19
**Your application should have a single point of access to services. How should you implement this?**

The recommended way to implement a single point of access to services for your application is by using AWS API Gateway. The AWS API Gateway acts as a front door to your application, allowing you to define and manage APIs that provide access to your backend services. It serves as a central entry point for all client requests, allowing you to control and manage the traffic to your services effectively.

### Question 19 of 19
**Auto scaling is set up, and you now want to verify it. What is a best practice to verify that the instance failovers are working correctly?**

A best practice to verify that instance failovers are working correctly in an auto scaling setup is to simulate a failover by terminating an instance and verifying the other instances have handled the additional processes. By intentionally terminating an instance, you can observe if the remaining instances in the auto scaling group automatically take on the workload of the terminated instance, ensuring the desired level of high availability and fault tolerance. This validation helps ensure that your auto scaling configuration is working as expected and that instances can handle failover scenarios effectively.

## 3. Highly Available Database Options

### **Question 1: You are creating an RDS database and need to choose the instance type you want the database to run on. Which section is this on?**

To choose the instance type for the RDS database, you need to navigate to the **DB Instance size** section. Here, you can select the appropriate instance type based on your requirements and the workload of your database.

### **Question 2: How can you make the RDS database you are creating highly available?**

To make the RDS database highly available, you need to **Specify a Multi-AZ Deployment**. By setting the Multi-AZ Deployment option to "Yes," RDS will automatically replicate your database instance in another availability zone, providing redundancy and ensuring high availability in case of a failure.

### **Question 3: How do you implement an RDS database in several availability zones?**

To implement an RDS database in multiple availability zones, you should **Select the multi-AZ option** when configuring RDS. By enabling the multi-AZ option, RDS will automatically configure and replicate your database across multiple availability zones, as long as the database engine supports working across those zones.

### **Question 4: While creating an RDS subnet, you need to specify various details, including the name, description, VPC, and subnets. What else do you need to specify?**

In addition to the mentioned details, you need to specify the **availability zones** that you want the RDS subnet to span. This ensures that the RDS instances associated with the subnet are distributed across multiple availability zones, increasing fault tolerance and resilience.

### **Question 5: Which steps should you take when you want to improve your read posture by spreading the availability across availability zones?**

To improve your read posture and spread availability across availability zones, you should select **Actions > Add Reader**. This option allows you to expand the availability to other zones when reading from the database, distributing the read workload and potentially improving performance.

### **Question 6: You are using ElastiCache Memcached and want to minimize the impact of an AZ failure. Which action should you take to do this?**

To minimize the impact of an availability zone (AZ) failure when using ElastiCache Memcached, you should **Create a subnet in each AZ in a VPC**. By creating subnets in multiple availability zones within a virtual private cloud (VPC), you ensure that your ElastiCache Memcached nodes are distributed across AZs, reducing the risk of data loss or service interruption in case of an AZ failure.

### **Question 7: You create an inbound rule and specify the source to contain an IP of 10.0.0.0/16. Why?**

Specifying the source IP address in the inbound rule as **10.0.0.0/16** allows any machine within the VPC to connect to the database. By using this CIDR block, all IP addresses within the 10.0.0.0/16 range are permitted to establish connections with the database, ensuring unrestricted access from any machine within the VPC.

### **Question 8: Amazon Neptune is designed to run on AWS and is fully managed by AWS. Which type of database is it?**

Amazon Neptune is a **graph database** designed to run on AWS and fully managed by AWS. It is optimized for handling complex relationships between data points and supports semantic queries using nodes, edges, and properties to represent and store data.

### **Question 9: There is a table within DynamoDB that you want to convert to a global table. What must you do to make it a global table?**

To convert a table within DynamoDB into a global table, you must **enable Streams** for that table. Streams capture and log the data modifications

 in the table, which is necessary for replicating the changes across multiple AWS regions in a global table setup.

### **Question 10: You created a table, and now want to convert it to a global table. What should you do after you enable the streams?**

After enabling streams for a DynamoDB table, to convert it into a global table, you should **Add regions**. Adding regions allows you to specify the AWS regions where you want the table to replicate its data, ensuring global availability and resilience.

### **Question 11: How can you ensure the integrity of data you put in the AWS?**

To ensure the integrity of data stored in AWS, you should use **Encryption at rest and Encryption in transit**. Encryption at rest protects the data stored in AWS services by encrypting it while at rest, and encryption in transit secures the data as it travels between different components and services within the AWS infrastructure.

### **Question 12: After evaluating the performance over several months, you realize you do not need as many shards and want to reduce the overall number of shards. Where can this be accomplished in the web console?**

To reduce the overall number of shards in the web console after evaluating performance, you should **Select the node and then select Delete Shard**. By selecting the node associated with the shard and deleting it, you can effectively reduce the number of shards and adjust the scale of your infrastructure accordingly.

### **Question 13: Which step should you take to ensure your Memcached nodes are evenly distributed when you create a cluster?**

To ensure even distribution of Memcached nodes when creating a cluster, you should **Choose No preference from the Availability zones placement section**. This option allows AWS to distribute the Memcached nodes across availability zones in a balanced manner, maximizing performance and fault tolerance.

### **Question 14: Your ElastiCache for Redis is set up, but the primary node failed. There are two other nodes. How does ElastiCache handle the failure?**

In the event of a primary node failure in ElastiCache for Redis with two other nodes, ElastiCache handles the failure by **making the replica with the least amount of replication lag the primary**. It selects the replica that has the least delay in replicating data from the primary node and promotes it as the new primary to continue serving requests.

### **Question 15: While examining the creation of keyspaces, you are also interested in the replication strategy. How is this handled in the current version?**

In the current version, the replication strategy for creating keyspaces in a database is **handled using a single region strategy**. The option to implement a multiregion strategy or a global replication strategy is not available in the current version. However, future versions may introduce these capabilities.

### **Question 16: How can you create an ElastiCache subnet group across three availability zones?**

To create an ElastiCache subnet group across three availability zones, you can use **the web console, CLI, or ElastiCache API**. These tools provide the necessary interfaces and commands to define and configure the subnet group, specifying the desired availability zones for optimal distribution and fault tolerance.

## 4. Highly Available Storage Options

## 5. Data Protection