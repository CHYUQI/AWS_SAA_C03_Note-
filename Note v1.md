# Chapter 1: IAM user and polices, roles, groups 
1. ROOT account is not recommend to use, instead you should create IAM USERs to access all aws resources.
1. Alias of IAM login refers to the account id. It does not mean IAM is a account.
1. MFA is mostly required in ROOT and IAM, you should create MFA in virtual MFA devices or MFA Key Fob,  third party or exclusive.
1. Group is a set of users, a group can be attached with permission polices, usally required.
1. Role is a set of permission policies for temporary usage, must contain trust policies. We will talk about that later.
1. In this chapter, the JSON we talk about, is **Identity-based Policy**, it looks like this:
```JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3BucketReadWrite",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::corp-prod-data-bucket",
        "arn:aws:s3:::corp-prod-data-bucket/*"
      ]
    },
    {
      "Sid": "DenyActionsOutsideTokyoRegion",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "ap-northeast-1"
        }
      }
    }
  ]
}
```
- This is can be mounted on IAM users, IAM groups and IAM roles.
- In the futrue, there are lots of differnt JSON, but they are all called:

- **IAM Policy Languages**

7. Region and AZ is the basic of AWS services, but not all the services are provided in all regions.
1. A region is a cluster of data centers, choose the closest region around you or your customers.
1. Prices all also various from regions to regions.
1. THere are 3 to 6 AZs in a region, usally 3.
1. An AZ is composed of one or more discrete data centers with all redundance.
1. The reson why AZ are seperated from each others is for disaster isolation.
1. AvabilityZones are connected in networks.
1. CLI and cloudshell are EZ, so nothing to say about it, except accesskey.
1. Acess Keys has ID and secret.
1. AWS provieds security tools such as IAM Credentials Report (account-level) and IAM Acess Advisor (users-level).
![summery of chapter 1](image.png)
---


