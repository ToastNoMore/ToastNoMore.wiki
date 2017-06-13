White Papers | https://aws.amazon.com/whitepapers/  
Analyst Reports | https://aws.amazon.com/resources/analyst-reports/   
Certification Preparation | https://aws.amazon.com/certification/certification-prep/    

CloudFormation Designer | https://console.aws.amazon.com/cloudformation/designer
* Cloud Formation Documents | http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html   
    * Pseudo Paramter Reference | http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/pseudo-parameter-reference.html
* acloud.guru examples https://github.com/acantril/aCloudGuru-AdvancedCloudFormation 

## VIDEOS
What is Cloud Computing? | https://www.youtube.com/watch?v=j8wRkZLbkzw
1. Pay for infrastructure as you need it
2. Lower total cost of IT
3. You don't need to guess capacity 
4. Increase innovation: experiment fast with low cost and low risk
5. Get rid of undifferentiated heavy lifting
6. Go global instantly (9 regions, 25 Availability Zones (2013))


## EBS
I/O Credits: 5,400,000 initial balance  
Max burst performance: 3,000 IOPS  
  
                                     (Credit balance)
       Burst duration  =  ------------------------------------  
                          (Burst IOPS) - 3(Volume size in GiB)
  
Each volume receives an initial I/O credit balance of 5.4 million I/O credits, which is enough to sustain the maximum burst performance of 3,000 IOPS for 30 minutes.   
   
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSVolumeTypes.html  


