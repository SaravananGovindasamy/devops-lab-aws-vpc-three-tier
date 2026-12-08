###My plan

Start VPC with "10.15".0.0/16 and this is going to be my network.

For subnets (256 - 5 = 251 available addresses), Create 2 subnets with 2 different AZs so that if one fails, there is another one running. They are as follows:
1. **WEB TIER** : web-a "10.15.1".0/24 in us-east-1a and web-b "10.15.2".0/24 in us-east-1b (Public subnets) 
2. **APP TIER** : app-a "10.15.11".0/24 in us-east-1a and app-b "10.15.12".0/24 in us-east-1b (Private subnets)
3. **DATA TIER** : data-a "10.15.21".0/24 in us-east-1a and data-b "10.15.22".0/24 in us-east-1b (Private subnets)

Q1. Why /24 for three tiers when the VPC is a /16? What would you regret in two years if each subnet were a /28?

A1. /24 provided us the entire last digit in the address which means we get 251 (0 to 255 minus 5 reserved for AWS) available addresses, while this is a good number when compared to /28 which blocks additional 4 bits of the 8 bit last digit, so we get only 11 (16 minus 5 reserved for AWS) which is very low and might be a problem in the longer run when the app grows.

Then, create Elastic IP and NAT Gateway on the web-a subnet and the 3 route tables for the 3 tiers are configured according to the lab.

Q2. The data route table has no route to 0.0.0.0/0. A database in it cannot download an update. How do you patch it anyway? 

A2. I believe we can use AWS Systems Manager (SSM) to patch the database hosts without giving it direct internet access. Alternatively, we can also use a jump server to do the patch work.

For security groups, (i) Create a security group for "Web Tier" with internet facing rule, (ii) Create a security group for "App Tier" which allows connection only to "Web Tier", and (iii) Create a security group for "Data Tier" which allows connection only to "App Tier".

Q3. Security groups are stateful: you never write a rule for the reply. Say in your own words what that means for the data group, and why there is no inbound rule for the web tier anywhere in it.

A3. I think that the data group should respond to inbound traffic from the app and the response is automatically sent back to the app server, but there is no inbound rule for the web tier on this data group as it is not necessary for the web tier to directly contact the data tier, meaning only the app tier('s inbound rule) should be the only direct contact with the data tier and nothing else.

Now, create a network ACL for both data subnets with inbound and outbound rules only to the app subnets.

Q4. Because the ACL is stateless, the replies from the database need their own outbound rule. Why do the replies use ports 1024-65535 and not 5432? What happens to an apt download in the data tier now?

A4. Port 5432 is the database's listening port and when the database replies, it should use the application's ephemeral source port (1024–65535), so the ACL needs a separate outbound rule allowing that port range. Now, apt downloads from the data tier will fail because the ACL allows only PostgreSQL traffic to and from the app subnets. All other traffic are denied.

Part-5:

Q5. "Can a host in the data subnets reach the internet?" Find two independent ways to prove the answer is no.

A5. No, because if we run `aws ec2 describe-route-tables --filters "Name=tag:student,Values=$(bash .lab/handle.sh)" --query 'RouteTables[].[Tags[?Key==`Name`]|[0].Value,Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId]]'`, we can from the output (clipped) below that the lab-route-data-tier-saravanan has only the main VPC route and nothing else which means that the internet 0.0.0.0/0 can't reach it. Also, from the ACLs command `aws ec2 describe-network-acls --filters "Name=tag:student,Values=$(bash .lab/handle.sh)"` we can see in the output2 that it is associated with the data subnets and only allows TCP 5432 traffic inbound from the app subnets and ephemeral reply traffic (TCP 1024–65535) outbound to them. All other traffic are denied, which means no internet access.

Output (clipped): 
```json
[
        "lab-route-data-tier-saravanan",
        [
            [
                "10.15.0.0/16",
                "local",
                null
            ]
        ]
    ]
```
Output2:
```json
{
    "NetworkAcls": [
        {
            "Associations": [
                {
                    "NetworkAclAssociationId": "aclassoc-02880466a9e249126",
                    "NetworkAclId": "acl-0dd89481414b3d27e",
                    "SubnetId": "subnet-06712ee25be4cedaf"
                },
                {
                    "NetworkAclAssociationId": "aclassoc-0b050ef022282c741",
                    "NetworkAclId": "acl-0dd89481414b3d27e",
                    "SubnetId": "subnet-084d0c34d1d504bdf"
                }
            ],
            "Entries": [
                {
                    "CidrBlock": "10.15.11.0/24",
                    "Egress": true,
                    "PortRange": {
                        "From": 1024,
                        "To": 65535
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 100
                },
                {
                    "CidrBlock": "10.15.12.0/24",
                    "Egress": true,
                    "PortRange": {
                        "From": 1024,
                        "To": 65535
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 110
                },
                {
                    "CidrBlock": "0.0.0.0/0",
                    "Egress": true,
                    "Protocol": "-1",
                    "RuleAction": "deny",
                    "RuleNumber": 32767
                },
                {
                    "CidrBlock": "10.15.11.0/24",
                    "Egress": false,
                    "PortRange": {
                        "From": 5432,
                        "To": 5432
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 100
                },
                {
                    "CidrBlock": "10.15.12.0/24",
                    "Egress": false,
                    "PortRange": {
                        "From": 5432,
                        "To": 5432
                    },
                    "Protocol": "6",
                    "RuleAction": "allow",
                    "RuleNumber": 110
                },
                {
                    "CidrBlock": "0.0.0.0/0",
                    "Egress": false,
                    "Protocol": "-1",
                    "RuleAction": "deny",
                    "RuleNumber": 32767
                }
            ],
            "IsDefault": false,
            "NetworkAclId": "acl-0dd89481414b3d27e",
            "Tags": [
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                },
                {
                    "Key": "student",
                    "Value": "saravanan"
                },
                {
                    "Key": "Name",
                    "Value": "clippy-data-saravanan"
                }
            ],
            "VpcId": "vpc-09b7618fc79066065",
            "OwnerId": "686699774218"
        }
    ]
}
```