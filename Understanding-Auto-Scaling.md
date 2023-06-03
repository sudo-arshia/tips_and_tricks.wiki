Auto Scaling is a fundamental concept for designing and building efficient and highly available systems in AWS. It enables you to take advantage of elastic capacity to respond to changes in demand for the IT services you provide. By configuring Auto Scaling, you can add or reduce the available compute power in your environment dynamically.

## Components of Auto Scaling

The core components of Auto Scaling include:

### 1\. **Launch Configurations and Launch Templates**: 
Launch configurations and launch templates define the specifications for starting EC2 instances. They include parameters such as the AMI, instance type, and actions to be performed on boot. Launch templates allow for multiple versions, offering flexibility in launching instances of different sizes.

### 2\. **Auto Scaling Groups**: 
An Auto Scaling group (ASG) encapsulates the details of launching EC2 instances. It requires a launch configuration or launch template to determine the instance types to start. You specify the initial number of instances, the VPC, and subnets where new instances will be placed. ASGs are commonly used with load balancers for distributing traffic.

### 3\. **Scaling Policies**: 
Scaling policies define the actions taken by Auto Scaling based on specific triggers. They include scaling out (increasing compute power) and scaling in (reducing instances). Scaling policies are integrated with CloudWatch alarms, which monitor metrics such as CPU utilization. You can trigger scaling events based on specific conditions or schedule them at predefined intervals.

## Design Considerations for Auto Scaling

When implementing Auto Scaling, consider the following factors:

### 1\. **Subnets and Availability Zones**:
 Distribute your instances across multiple subnets and availability zones to ensure high availability and avoid single points of failure.

### 2\. **Scaling Policies and Subnets**:
 Account for the number of subnets in your scaling policies. For example, consider launching instances as a multiple of the number of subnets to maintain balanced distribution.

### 3\. **Minimum and Desired Instances**:
 Specify the minimum and desired number of instances in your ASG based on your workload requirements. Auto Scaling will manage instances, replacing unhealthy ones and maintaining the desired capacity.

### 4\. **Boot Time and Workload**: 
Consider the boot time of instances based on the specified AMI. If you have unpredictable workload shifts, minimize boot time to ensure quick scaling. Scheduled workload changes allow for more relaxed boot time requirements.

### 5\. **Application Performance and CloudWatch Alarms**: 
Understand your application's performance constraints and create appropriate CloudWatch alarms. These alarms trigger scaling events based on metrics such as CPU utilization or network traffic.

### 6\. **Spot Instances**: 
Explore incorporating Spot instances into your design to optimize costs. Spot instances are available at a significant discount and can be leveraged alongside Auto Scaling.

To effectively use Auto Scaling, deep operational intelligence about your application's full stack is crucial. Identify bottlenecks and utilize available tools to alleviate them. Engage with software vendors to ensure your application is compatible with Auto Scaling and can effectively utilize its capabilities.

Auto Scaling is a powerful tool, but its configuration can be complex. By considering these step-by-step details and design considerations, you can harness the benefits of Auto Scaling for your AWS infrastructure.