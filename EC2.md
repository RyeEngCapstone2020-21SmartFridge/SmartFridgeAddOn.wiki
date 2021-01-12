User: `ec2-user`

Address: `ec2.inmyfridge.info`

Connect command: `ssh -i "smart-fridge-ec2-key.pem" ec2-user@ec2.inmyfridge.info`

Connect using your preferred method, the above command, or simply use the **ec2-connect.sh** script in the repo. This script accepts an optional argument for the path to the key, but defaults to "../smart-fridge-ec2-key.pem", so I recommend storing the key in the same directory as your repo root folder.

***

Right now the instance has its [its SSH and HTTP ports open to anyone,](https://ca-central-1.console.aws.amazon.com/ec2/v2/home?region=ca-central-1#SecurityGroup:securityGroupId=sg-0dbd30f3c9351ab31) I figured this is fine because we need credentials for SSH and plan to have authentication for HTTP. Otherwise we'd have to add all of our IPs to the rule list and that would be annoying if they change and whatnot.

***

The instance has an associated [Elastic IP Address](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html), to keep a consistent address. I created a record in our [hosted zone (our domain)](https://console.aws.amazon.com/route53/v2/hostedzones#ListRecordSets/Z01714912OA1XQZ2ULH4) that redirects ec2.inmyfridge.info to the respective elastic IP address.

***

**Note 1:** Do not commit credential files to the repo.

**Note 2:** If we turn off our EC2 instance I think we might need to release the elastic IP address to avoid a bill.

[EC2 Management Console](https://ca-central-1.console.aws.amazon.com/ec2/v2/home?region=ca-central-1#Instances:)
