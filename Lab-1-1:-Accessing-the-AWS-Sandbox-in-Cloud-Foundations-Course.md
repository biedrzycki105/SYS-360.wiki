## Goals for this lab:
* Configure your account on the AWS Canvas site
* Use the AWS Academy Terminal
* Use the AWS Academy Console
* Launch an EC2 Instance
* Use SSH to access EC2 Instance
## Lab
### Deliverable 1: Output from `aws sts get-caller-identity` from AWS terminal
* ![{7652F510-363B-4633-A2BA-226D2F6263C9}](https://github.com/user-attachments/assets/8daf128c-265f-4436-83c9-aad9ec921240)
### Deliverable 2: AWS Console from Sandbox
* To access the AWS Console, click the AWS button
  * ![{0DDE4D11-25DC-4981-8023-AD9DAB9F6220}](https://github.com/user-attachments/assets/5fe770aa-9b1f-44a9-9a9d-66923553d7a5)

* ![{7F310B3D-C6C9-4624-A59E-D68000E41FC7}](https://github.com/user-attachments/assets/7db4910e-cfa3-4c36-8ae9-b199d015ca39)
### Deliverable 3: Create Instance and Show Instance Running 
* Search EC2 at top
* Go to EC2 Dashboard
* Click on Instances from the side menu
* "Launch instances" button will take you to "Launch an Instance" page
* Name it using your name
* Settings: 
  * Amazon Machine Image: Amazon Linux 
  * Instance Type: t2.micro (Free Tier Eligible) 
  * Key Pair: Default key pair (vockey)
  * Create new Security group that allows Inbound SSH for anywhere
* It will take a few minutes to initialize
* ![{DA249BDF-3531-41E0-A4FF-AB5638A3365D}](https://github.com/user-attachments/assets/a3ebf2b3-8d36-43c5-83b9-6cfbe3ea6215)
### Deliverable 4: SSH to Instance  
* Download the PEM file (found in Details tab on AWS terminal)
* `ssh -i .\labsuser.pem ec2-user@<public-ip>`
  * ![{A88BAED0-1FA7-43B8-B5AA-6F0FA63D99CF}](https://github.com/user-attachments/assets/899b6692-3f72-4ac5-a651-3e57f85156ed)


