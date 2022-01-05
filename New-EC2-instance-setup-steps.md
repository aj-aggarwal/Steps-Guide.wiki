## EC2 Instance setup steps:
* Login to AWS console
* Go to EC2 dashboard and select the "Launch instance" option
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19567250-20c4edcc166a89bed07c42a74b8108d1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T072504Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=9746d2830f904b94f7ff29b0418be328b8df9567521bddb2eedc36cdb4a8c256)
* Choose an AMI image. Select Ubuntu 18.04 or 20.04
![](file:///home/aggarwal/Pictures/Screenshot%20from%202022-01-03%2019-34-41.png)

* Choose an Instance Type. And click on the "Review and Launch" button at the bottom right. I selected t2.micro (free tier eligible) for the test server. 
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19567812-fdd609db6590c2901204293b2a29334d.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T073248Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=6a29b4e0ff2b1a6e32888ac0180a9504c31c8ce24a1e7a4760b644ce4fea1412)

* On the review mode click on the "Launch" button in the bottom right.
* Download and place the key pair in a safe place and click Launch. Key pairs are only downloaded once for an instance and these are always required to connect to the instance using SSH.
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19568181-017c73723971894c786c338d5f1476e0.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T073831Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=f5a23b23b03f197c152887319facf1e0b4f045fd0220a994a169a1ebe5795cc9)

* After this instance will be ready in a few minutes and can be found in the instances list.
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19568435-bbaecc8ef6f64b3c48dcdf972f222aa1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T074036Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=2e88f262dc824990b758b76ced0369674e34d85af23335c62dc7a6b2c6c2c506)

* Select the newly added instance and select the "Security" tab in the bottom section
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19568731-85a3016c52c0b3929f4f87617b6db902.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T074446Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=a2b198479aafadbdcd8984e4bd580e587880877f5f0f6f95aa033f9dd234370e)

* Click on Security group link
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19568772-4e1df22f27565a869eb942a95ba70f11.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T074756Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=0e6fe3f636a3dce96515fccdc387eb705f18e144f6db3378a1af6f96aab117d0)

* Edit inbound rules
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19568831-eac3c4481f26ed17661940d4b8431536.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T074912Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=ee3b28cb0b5da4b06cb4806f724196c6d557aee43eb42a8d2f7f15ab23c66ee4)

* Add new rules like this screenshot and save the rules:
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19569379-ae98a6604b44b929f920e36010c8f068.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T075419Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=7325d19b03cbf8324f9d23badbeb1186e09a7ae9f932f85a74cea398ae7a6e4b)

* Now EC2 instance is ready and is accessible from public IP.

## Connect to EC2 instance from Local machine using SSH (Ubuntu):

* Run this command on terminal to connect to ec2 instance. In this command replace "your-key-pairs.pem" with the file name you downloaded while instance creation. And replace "publicIpv4DNS" with your instance public IPv4 DNS.

`ssh -i your-key-pairs.pem ubuntu@publicIpv4DNS`

* Here is the screenshot for command run on my local:
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19570152-fd4a746b7595918cee9699126ded4bc1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T080719Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=09593f5430bd1ae44098e1115a5d507584b23f5200f6083bd96df11b543d66c9)

* Now you are connected to the EC2 instance on your local.