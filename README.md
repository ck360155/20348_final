OVERVIEW


Static nginx application, may be deployed on any Amazon Linux23 instance

DIAGRAM


<img width="812" height="972" alt="cisn73a_final_diagram" src="https://github.com/user-attachments/assets/433c61e4-b41e-448e-9259-5989287308ce" />
![Uploading image.png…]()


DEPLOYMENT


May be launched by running the application through EC2 User Data, or by utilizing cisn73a_final_template.yaml as the template file when launching through CloudFormation


EC2


Create a launch template with the user data along with instance size of your choice (t3.micro is more than sufficient for this application)

Create an instance target group and an application load balancer across desired number of subnets

Create an auto scaling group and append the target tracking policy tracking CPU use

Create a CloudWatch alarm for extended high average CPU usage

Proceed with stress test to ensure services are operational


Elastic Beanstalk


Utilize the attached final_v1.zip file and upload to a load balanced Elastic Beanstalk environment with your choice of instances and ensure everything is healthy

To update the package to v2, utilize the attached final_v2.zip and upload and deploy the new version.

Due to the small size of the application an all-at-once deployment strategy is recommended.



CloudFormation


Utilize the attached cisn73a_final_template.yaml, deploy with parameters of your choice (again, t3.micro is more than sufficient)

NOTE: Ensure the AMI is compatible with Amazon Linux 2023

Confirm that creation is successful and the application is accessible via URL

