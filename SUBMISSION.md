# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your CIDR plan and the commands you used (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route table of each tier (`aws ec2 describe-route-tables`). Which one has the internet gateway, which has the NAT, which has neither, and what does that mean for the data tier?

**Your answer:**

Command: `aws ec2 describe-route-tables --filter "Name=vpc-id,Values=vpc-09b7618fc79066065"`

Output: 
```json
{
    "RouteTables": [
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-06374b1d005c8d8a5",
                    "RouteTableId": "rtb-059233e811db7a6b5",
                    "SubnetId": "subnet-019fdba27a2cfd126",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-09b6c0e6d23f3f6ae",
                    "RouteTableId": "rtb-059233e811db7a6b5",
                    "SubnetId": "subnet-01df1a0b31ce899cc",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-059233e811db7a6b5",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.15.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "NatGatewayId": "nat-056fe64277f2916f0",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "student",
                    "Value": "saravanan"
                },
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                },
                {
                    "Key": "Name",
                    "Value": "lab-route-app-tier-saravanan"
                }
            ],
            "VpcId": "vpc-09b7618fc79066065",
            "OwnerId": "686699774218"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-03068b91419ade7cd",
                    "RouteTableId": "rtb-0734798f774bbaa7c",
                    "SubnetId": "subnet-062cb13301298c5b4",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-0aa1794d7b156a1a6",
                    "RouteTableId": "rtb-0734798f774bbaa7c",
                    "SubnetId": "subnet-0e8d23534bf187cd3",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0734798f774bbaa7c",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.15.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "GatewayId": "igw-04b709271d4c4a7d5",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "lab-route-web-tier-saravanan"
                },
                {
                    "Key": "student",
                    "Value": "saravanan"
                },
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                }
            ],
            "VpcId": "vpc-09b7618fc79066065",
            "OwnerId": "686699774218"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-0aed4f2ea66c9aadc",
                    "RouteTableId": "rtb-02c81c0e3d902bd8e",
                    "SubnetId": "subnet-06712ee25be4cedaf",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-084977cc7170aea95",
                    "RouteTableId": "rtb-02c81c0e3d902bd8e",
                    "SubnetId": "subnet-084d0c34d1d504bdf",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-02c81c0e3d902bd8e",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.15.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "lab-route-data-tier-saravanan"
                },
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                },
                {
                    "Key": "student",
                    "Value": "saravanan"
                }
            ],
            "VpcId": "vpc-09b7618fc79066065",
            "OwnerId": "686699774218"
        },
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-0fb827388999bf2b3",
                    "RouteTableId": "rtb-028aed11b0f616226",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-028aed11b0f616226",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.15.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [],
            "VpcId": "vpc-09b7618fc79066065",
            "OwnerId": "686699774218"
        }
    ]
}
```

Here, we can see that the lab-route-web-tier-saravanan has local route to 10.15.0.0/16 (VPC) and the created route to 0.0.0.0/0 (Internet Gateway: igw-04b709271d4c4a7d5), similarly, the lab-route-app-tier-saravanan shows the created route to 0.0.0.0/0 (NAT Gateway: nat-056fe64277f2916f0), while the lab-route-data-tier-saravanan has only the default local route and nothing else and that is intentional so that its instances have no direct route to the internet, which keeps the data tier isolated and prevents any inbound internet access. 

### Q2. Paste the security groups and the network ACL of the data tier. Why do you need both? Which one is stateful and what does that mean for the return traffic?

**Your answer:**

Commands: `aws ec2 describe-security-groups   --filters "Name=group-name,Values=clippy-data-saravanan"             "Name=tag:student,Values=$(bash .lab/handle.sh)"`
`aws ec2 describe-network-acls --filters "Name=tag:student,Values=$(bash .lab/handle.sh)"`

Output:
```json
{
    "SecurityGroups": [
        {
            "GroupId": "sg-0fe0a4f0668616f03",
            "IpPermissionsEgress": [
                {
                    "IpProtocol": "-1",
                    "UserIdGroupPairs": [],
                    "IpRanges": [
                        {
                            "CidrIp": "0.0.0.0/0"
                        }
                    ],
                    "Ipv6Ranges": [],
                    "PrefixListIds": []
                }
            ],
            "Tags": [
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                },
                {
                    "Key": "student",
                    "Value": "saravanan"
                }
            ],
            "VpcId": "vpc-09b7618fc79066065",
            "SecurityGroupArn": "arn:aws:ec2:us-east-1:686699774218:security-group/sg-0fe0a4f0668616f03",
            "OwnerId": "686699774218",
            "GroupName": "clippy-data-saravanan",
            "Description": "Allow inbound to clippy-app-saravanan",
            "IpPermissions": [
                {
                    "IpProtocol": "tcp",
                    "FromPort": 5432,
                    "ToPort": 5432,
                    "UserIdGroupPairs": [
                        {
                            "UserId": "686699774218",
                            "GroupId": "sg-09818598ff9749628"
                        }
                    ],
                    "IpRanges": [],
                    "Ipv6Ranges": [],
                    "PrefixListIds": []
                }
            ]
        }
    ]
}
```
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

The data security group allows TCP 5432 traffic from the application security group. Because it is stateful, database responses are automatically allowed back to the application servers.
The ACL is stateless, so it needs a separate outbound rule allowing TCP ports 1024–65535 for the database's reply traffic.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```text
PASS  no AWS keys in the repository
Your handle: saravanan (the checks look only at resources tagged student=saravanan)
== The VPC and its six subnets ==
PASS  exactly one VPC tagged lab=aws-vpc-three-tier and student=saravanan, a /16 in private address space
PASS  six subnets, two per tier, tagged Tier = web, app, data
PASS  each tier spans two different availability zones
PASS  subnets are /24 to /26, inside the VPC and do not overlap
PASS  only the web subnets give servers a public IP automatically
== Routes: who can reach the internet ==
PASS  web subnets: 0.0.0.0/0 goes to an internet gateway
PASS  app subnets: 0.0.0.0/0 goes to a NAT Gateway (out, not in)
PASS  data subnets: NO default route at all (no internet gateway, no NAT: not in either direction)
PASS  a NAT Gateway is available and sits in a WEB (public) subnet
PASS  the NAT Gateway and its Elastic IP are tagged student=saravanan (the teardown finds them by that tag)
PASS  an internet gateway is attached
== Security groups: each tier trusts only the one in front of it ==
PASS  security groups clippy-web, clippy-app and clippy-data exist
PASS  clippy-web: 80 and 443 from anywhere, nothing else
PASS  clippy-app: port 8000 from the clippy-web group only
PASS  clippy-data: port 5432 from the clippy-app group only
== The network ACL on the data subnets (the second lock) ==
PASS  a custom network ACL is associated with BOTH data subnets
PASS  inbound: TCP 5432 allowed from each app subnet, nothing else allowed
PASS  outbound: the replies (ephemeral ports 1024-65535) allowed to the app subnets only
PASS  no rule allows 0.0.0.0/0 on that ACL

ALL CHECKS PASSED (20/20)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```text
Checking account 686699774218, region us-east-1, handle saravanan
PASS  no VPC tagged student=saravanan
PASS  no NAT Gateway tagged student=saravanan (it bills every hour)
PASS  no Elastic IP tagged student=saravanan
PASS  no internet gateway, subnet or security group tagged student=saravanan

TEARDOWN VERIFIED (4/4) in account 686699774218
```
