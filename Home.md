## Welcome to the Aws-Audit-Details-Ushur wiki!
This documentation is the primary source of documentation for Aws-Audit-Details-Ushur.

### 1. Developed a Centralized Auditing script that gathers all details of AWS EC2 Instances, Alb rules, Security groups, and Route 53 entries in specified regions in the CSV file and Uploads them into S3 Bucket in AWS. Deployed it for Production, Dev, and QA accounts.
   * EC2 Details Contain Information about Instance ID, Instance Name, Instance Type, and Instance State.
   * Alb Details Contain Information about ALB Names, Target Groups, and respective DNS Names.
   * Security Group Details Contain Information about Security Group id, IP Permissions, and IP Permission Egress.
   * Route 53 Details Contain Information about all the Entries Names, Types, and DNS Names in the respective Hosted zone for Prod, Dev, and QA.

### 2. Developed a script that identifies the changes between yesterday’s EC2 instances and Today’s EC2 Instances.
<p align="center">
  <img src="https://user-images.githubusercontent.com/105628050/177479804-f29b6ee3-4aba-4024-a39c-6a988559925d.png" />
</p>


 
  
