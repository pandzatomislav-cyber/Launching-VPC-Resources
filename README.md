<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Launching VPC Resources

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-ec2)

**Author:** Tomislav Pandza  
**Email:** pandza.tomislav@gmail.com

---

## Launching VPC Resources

![Image](http://nextwork.ai/elated_teal_vibrant_raccoon/uploads/aws-networks-ec2_8ee57662)

---

## Introducing Today's Project!

### What is Amazon VPC?

A VPC provides a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. This is the fundamental purpose of a VPC.

### How I used Amazon VPC in this project

I used Amazon VPC to create private and public subnets, internet gateway, public and private route tables, security group and a private and public Network ACL. After that I launched a public and a private EC2 instance with the conguration pointed to the VPC I made. On top of that we made a key-value pair that we can use to access those instances directly without the console.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how it is easy to make a mistake when it comes to configuring your network settings before launching your EC2 instance.

### This project took me...

This project took me about an hour and a half

---

## Setting Up Direct VM Access

Directly accessing a virtual machine means logging into and managing the operating system or software of the machine as if you were using it in front of you, but over the internet

### SSH is a key method for directly accessing a VM

SSH traffic means Secure Shell. This acts as a verifier of our key-value pair that we have the right to access our instances and that we can manage them freely.

### To enable direct access, I set up key pairs

Key pairs are encrypted key-value pairs that come in a public one and a private one. These key pairs let us access our instances directly, in a safe way.

A private key's file format means that the contents of the file need to come in a different file type. Not every system or application can process all these formats, so choosing the right one is crucial.
My private key was in .pem format, which stands for Privacy Enhanced Mail, started off as a way to secure emails but has since become the go-to format for managing cryptographic keys because it is supported by many different types of servers e.g. EC2 instances!

---

## Launching a public server

I had to change my EC2 instance's networking settings by clicking on the edit in the Networking side before launching the instance. Here I adjusted which VPC, subnet and security group I want to assign it to. After that we launched the instance

![Image](http://nextwork.ai/elated_teal_vibrant_raccoon/uploads/aws-networks-ec2_88727bef)

---

## Launching a private server

My private server has its own dedicated security group because we do not want any outisiders accessing our resources.

My private server's security group's source is NextWork Public Security Group. This allows only those resources that are part of the same group to be able to communicate with each other

![Image](http://nextwork.ai/elated_teal_vibrant_raccoon/uploads/aws-networks-ec2_4a9e8014)

---

## Speeding up VPC creation

I used an alternative way to set up an Amazon VPC! This time, I opted out for VPC and more where we had a resource map shown so when tailoring the resources, you can see the change directly.

A VPC resource map is a map of all your resources you are about to launch depending on your prefered settings.

My new VPC has a CIDR block of 10.0.0.0/16. It is possible for my new VPC to have the same IPv4 CIDR block as my existing VPC because VPCs are by default separated from each other even if in the same region.

![Image](http://nextwork.ai/elated_teal_vibrant_raccoon/uploads/aws-networks-ec2_1cbb1b88)

---

## Speeding up VPC creation

### Tips for using the VPC resource map

When determining the number of public subnets in my VPC, I only had two options of zero or any number of availability zones I am allowed to have in my region. 

The set up page also offered to create NAT gateways, which is a way of connecting your instances in private subnets to internet without any inbound traffic. This is used when you need your resources to have access to any updates or patching.

![Image](http://nextwork.ai/elated_teal_vibrant_raccoon/uploads/aws-networks-ec2_8ee57662)

---

---
