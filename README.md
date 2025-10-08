# Mini-Project-Configuring-Auto-Scaling-with-ALB-using-Launch-Template 

## Purpose: 

In this project, you will learn how to configure Auto Scaling in AWS with an Application Load Balancer (ALB) using a Launch Template. The project aims to demonstrate the automatic scaling of EC2 instances based on demand, while leveraging the benefits of a launch Template. 

## Objectives: 

1. **Create Launch Template:** 

- Learn how to create a Launch Template with the required specifications.

2. **Set up Auto Scaling Group:**

- Configure an Auto Scaling group to manage the desired number of EC2 instances using the Launch Template. 

3. **Configure Scaling Policies:**

Set up scaling policies to adjust the number of instances based on demand.

4. **Attach ALB to Auto Scaling Group:**

- Connect the Auto Scaling group to an existing ALB.

5. **Test Auto Scaling:**

- Verify that the Auto Scaling group adjusts the number of instances in response to changes in demand. 

## Project Tasks: 

## Task 1: Create Launch Template 

1. Log in to the AWS Management Console.

![Console Home](./img/01.%20Console%20Home.png) 

2. Navigate to the EC2 service. 

3. In the left navigation pane, click on “Launch Templates.” 

![Navigate to EC2 and Click Launch Templates](./img/02.%20Navigate%20to%20EC2%20and%20Click%20Launch%20Templates.png)

4. Click the “Create launch template” button. 

![Click Create Launch Templates](./img/03.%20Click%20Create%20Launch%20Templates.png) 

5. Configure the launch template settings, including the AMI, instance type, and user data.

![Configuring Launch Template](./img/04.%20Configuring%20Launch%20Template%20.png) 

![Configuring Launch Template Cont](./img/05.%20Configuring%20Launch%20Template%20Cont..png) 

![Configuring Launch Template Cont](./img/06.%20Configuring%20Launch%20Template%20Cont..png) 

![Configuring Launch Template Cont](./img/07.%20Configuring%20Launch%20Template%20Cont.png) 

![Configuring Launch Template Cont](./img/08.%20Configuring%20Launch%20Template%20Cont.png) 

![Create Launch Template](./img/09.%20Create%20Launch%20Template.png) 

![Template Successfully Created](./img/10.%20Template%20Successfully%20Created.png) 

## Creating Target Group 

- Navigate to EC2 dashboard by the left hand pane click target groups. 

![Navigate to EC2 Dashboard and Click Target Croup](./img/11.%20Navigate%20to%20EC2%20Dashbord%20and%20Click%20Target%20Croups.png) 

- Click create target group. 

![Click Create Target Croup](./img/12.%20Click%20Create%20Target%20Group.png) 

- Configuring the target group. 

![Target Group Configuration](./img/13.%20Target%20Group%20Configuration.png) 

![Target Group Configuration Cont](./img/14.%20Target%20Group%20Configuration%20Cont.png) 

![Target Group Configuration Cont](./img/15.%20Target%20Group%20Configuration%20Cont.png) 

- Created successfully. 

![Successfully Created Target Group](./img/18.%20Successfully%20Created%20Target%20Group.png) 

## Creating Application Load Balancer 

- From the EC2 left hand pane click create load balancer. 

![Click Create Load Balancer](./img/19.%20Click%20Create%20Load%20Balancer.png) 

- Compared and select type of application load balancer. 

![Compare and Select Load Balancer](./img/20.%20Compare%20and%20Select%20Load%20Balancer.png) 

![Application Load Balancer Configuration Cont](./img/21.%20Application%20Load%20Balancer%20Configuration.png) 

![Application Load Balancer Configuration Cont](./img/22.%20%20Application%20Load%20Balancer%20Configuration%20Cont.png) 

![Application Load Balancer Configuration Cont](./img/23.%20%20Application%20Load%20Balancer%20Configuration%20Cont.png)

![Application Load Balancer Configuration Cont](./img/24.%20%20Application%20Load%20Balancer%20Configuration%20Cont.png) 

![Application Load Balancer Configuration Cont](./img/25.%20%20Application%20Load%20Balancer%20Configuration%20Cont.png) 

![Successfully Created Application Load Balancer](./img/26.%20%20Successfully%20Created%20Application%20Load%20Balancer%20Configuration.png) 

![Application Load Balancer Dashboard](./img/27.%20Application%20Load%20Balancer%20Dashboard.png) 

## Task 2: Set Up Auto Scaling Group 

1. In the AWS Management Console, navigate to the EC2 service.

2. In the left navigation pane, click on “Auto Scaling Groups.” 

![Click Auto Scaling Groups](./img/28.%20Click%20Auto%20Scaling%20Groups.png) 

3. Click the “Create Auto Scaling group” button.

![Click Create Auto Scaling Group](./img/29.%20Click%20Create%20Auto%20Scaling%20Group.png)

4. Choose “Use launch template” and select the Launch Template you created. 

![Choose Use Launch Template and Select Launch Template Created](./img/30.%20Choose%20Use%20Launch%20Template%20and%20Select%20Launch%20Template%20Created.png) 

5. Configure the Auto Scaling group settings, including the group name, desired capacity, and initial instances. 

![Auto Scale Configuration and Choose Instance Launch](./img/31.%20Auto%20Scale%20COnfiguration%20and%20Choose%20Instance%20Launch.png)

6. Set up additional configurations such as network settings, subnets, and scaling policies. 

![Auto Scale Configuration Cont and Attaching Load Balancer](./img/32.%20Auto%20Scale%20Configuration%20Cont%20and%20Attaching%20Load%20Balancer.png) 

![Configuring Group Size](./img/33.%20Configuring%20Group%20Size.png) 

![Review and Create Auto Scale Group](./img/34.%20Review%20and%20Create%20Auto%20Scale%20Group.png) 

![Successfully Created Auto Scale Group](./img/35.%20Successfully%20Created%20Auto%20Scale%20Group.png) 


## Task 3: Configure Scaling Policies 

1. In the Auto Scaling group configuration, navigate to the “Scaling policies” section. 

![Click Create Scaling Policy](./img/36.%20Click%20Create%20Scalinjg%20Policy.png)

2. Click on “Create scaling policy” and configure policies for scaling in and scaling out based on demand.

![Configuring the Scaling Policy](./img/37.%20Configuring%20the%20Scaling%20Policy.png) 

![Successfully Created Scaling Policy](./img/38.%20Successfully%20Created%20Scaling%20Policy.png)

## Task 4: Attach ALB to Auto Scaling Group 

1. In the Auto Scaling group configuration, navigate to the “Load balancing” section. 

![Navigate to Loading Balancing and Click Edit](./img/39.%20Navigate%20to%20Load%20Balancing%20and%20Click%20Edit.png)

2. Click “Edit” and select the ALB to associate with the Auto Scaling group.

![Updated Successfully](./img/40%20Updated%20Successfully.png) 

![EC2 Provision Cont](./img/41.%20EC2%20Provision.png)

![EC2 Provision Cont](./img/42.%20EC2%20Provision%20Cont.png) 


## Task 5: Test Auto Scaling 

1. Generate traffic to trigger scaling policies.

```sudo amazon-linux-extras install epel -y```

```sudo yum install stress -y```

```stress -c 4```

2. Monitor the Auto scaling group and number of instances adjust base on demand. 

![Monitoring Instances](./img/44.%20Monitoring%20Instances.png) 

![Monitoring Instance Cont](./img/45.%20Monitoring%20Instances%20Cont.png)

