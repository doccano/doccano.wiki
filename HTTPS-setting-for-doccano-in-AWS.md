# HTTPS settings for doccano in AWS


1. Create hosted zone in Route 53 
2. Create certificate in ACM
3. Create EC2 instance
4. Create ELB
5. Create A record in Route 53

**Attention: change AMI ID based on your region**

The AWS one-click deployment assumes the user is in the region us-east-1. If you are in another region, you can modify the [awsdeploy.yml](https://github.com/chakki-works/doccano/blob/master/awsdeploy.yml). You should replace the AMI id with the new AMI id in your region.


# Create hosted zone in Route 53  

HTTPS need a domain name. If you don't have one, you can register it by the AWS Route 53 service, or you can get one from other domain seller. 

After you get a domain name, you can create Hosted Zone by Route 53.

If you register domain from Route 53, you can find it in the `Hosted Zone`. 

![2B0FF02C-42DA-41D1-BFA1-31018BE006ED](https://ws3.sinaimg.cn/large/006tKfTcgy1g129z4l73rj311x0eg0x3.jpg)



# Create certificate in ACM

![22F3520E-909A-4215-B73A-DBB452E3D4E2](https://ws2.sinaimg.cn/large/006tKfTcgy1g12a2e3b0jj31fl0bh431.jpg)

You should replace the domain name by yours.

![image-20190314145326046](https://ws1.sinaimg.cn/large/006tKfTcgy1g12a3j5m3uj31f90fa0w4.jpg)





![image-20190314145344449](https://ws1.sinaimg.cn/large/006tKfTcgy1g12a3usb2bj30kk09bjsv.jpg)



![4FC120A2-6DB5-4F03-A209-12C22EDD6097](https://ws4.sinaimg.cn/large/006tKfTcgy1g12a8sd70xj31fv0hf7dm.jpg)



Don't forget to Create record in Route 53 in step 4. 

After you request a certificate, wait for a while, You should see the status become 'Issued'.



![3AAE20BC-FC34-4738-AED0-D7D67929F6FF](https://ws2.sinaimg.cn/large/006tKfTcgy1g12a5jwbprj316t0f8q9b.jpg)

# Create EC2 instance

In this part, you can just click the launch button to create a EC2 instance.

[![AWS CloudFormation Launch Stack SVG Button](https://cdn.rawgit.com/buildkite/cloudformation-launch-stack-button-svg/master/launch-stack.svg)](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/create/review?templateURL=https://s3-external-1.amazonaws.com/cf-templates-10vry9l3mp71r-us-east-1/20190732wl-new.templatexloywxxyimi&stackName=doccano)

# Create ELB

![image-20190314150439785](https://ws3.sinaimg.cn/large/006tKfTcgy1g12af7jgjtj30f203z74t.jpg)

Click the `Create Load Balancer` button and select `Application Load Balancer`.

Fill the name, change protocol to HTTPS, and do not forget add at least two availability zones. Make sure the zone that EC2 instance created is included. 

![02BE83A7-4C43-48BE-BCF0-95D2DF7C603D](https://ws4.sinaimg.cn/large/006tKfTcgy1g12ahauefsj30yn0mngts.jpg)

Select the certificate we created early.

![image-20190314151004337](https://ws1.sinaimg.cn/large/006tKfTcgy1g12akui5v6j30qv0c0418.jpg)

You can select the same security groups created when you create the EC2 instance.

![image-20190314151110756](https://ws2.sinaimg.cn/large/006tKfTcgy1g12alzyg5uj312r0a9go9.jpg)

Or you can create a new one

![image-20190314151253917](https://ws1.sinaimg.cn/large/006tKfTcgy1g12ansm91pj31c10bddie.jpg)



Fill the target group name and leave others defualt.

![image-20190314151314109](https://ws2.sinaimg.cn/large/006tKfTcgy1g12ao4yvatj30qf0fjtam.jpg)

Add the instance to registered.

![image-20190314151358736](https://ws2.sinaimg.cn/large/006tKfTcgy1g12aowvgsoj316y0f4adg.jpg)

Then review and create.

# Create A record in Route 53

Back to route 53, and click `Create Record Set`. Fill the subname and the ELB name in the `Alias Target`.

![image-20190314151601030](https://ws1.sinaimg.cn/large/006tKfTcgy1g12ar1891fj30bx0nmjtm.jpg)

Finally, you can access the doccano by HTTPS.

![image-20190314151841872](https://ws3.sinaimg.cn/large/006tKfTcgy1g12attecckj30qg09mjsa.jpg)