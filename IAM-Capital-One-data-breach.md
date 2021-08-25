# Capital One Data Breach
1. One of the most devestating data breaches of all time
2. ~1 mil social insurance numbers of Canada credit card numbers
3. ~140,000 social security numbers
4. 80,000 linked bank accounts 

__AWS reported "attack occurred due to a misconfiguration error at the
application layer of a firewall installed by Capital One, exacerbated by permissions set
by Capital One that were likely broader than intended. After gaining access through
the misconfigured firewall and having broader permission to access resources, we
believe a SSRF attack was used (which is one of several ways an attacker could have
potentially gotten access to data once they got in through the misconfigured
firewall."__

## TIMELINE for "Erratic"
1. Used TOR to attempt connections, develop scripts, connections to the servers established
2. Customer information posted public on GitHub pages
    * Get Credentials - WAF account or IAM account for elevated role access to AWS web application firewall
    * List Buckets - used security credentials to list files and folders via S3 buckets
    * Download files - used WAF roles account to download files
3. Shared publicly on Slack channel
4. Capital One receives email about leak


## Attack Scenario
1. Login to the EC2 instance using SSH
2. Discover a weak IAM role - call the metadata service endpoint from the SSH command prompt - endpoint must have returned a role - WAF role
3. Gain temporary credentials - use role name to query endpoints to get temporary credentials
4. Gain Access to S3 buckets by calling AWS S3 list and Sync CLI commands - aws s3 ls - list all buckets with IAM role and sync used to download all resources from bucket
5. Poor security architecture

*Plausible security solution would be to add additional layer using a webserver that sits in front of the bucket as well as a least priviledge IAM role*

## Predicted Configs and Usage for Attack
1. Firewall misconfiguration
2. Excessive permissions to an IAM role allowing access to private s3 buckets
3. SSRF attack - tricks server into executing commands on behalf of a remote user, enabling a proxy for requests
4. AWS metadata service provides temporary credentials that gives node access based on permisiion policy in instance IAM role
5. Ec2 - unnecessary shell access
6. S3 Bucket - high level permissions, use of the WAF role account for requisite permissions

## AWS Governance Practices
1. Ec2 instances should not have IAM roles that allow attaching or replacing role policies in any production environment
2. Clean up unused resources
3. Review S3 bucket permissions
4. Security and compliance reviews offered automated by Cloudneeti
5. Other AWS services such as CloudTrail, CloudWatch, AWS Lambda services to review and automate actions on S3 resources
6. Review IAM roles on routine basis
7. Do not share roles across applications
8. Each application or Ec2 instance would have its own IAM role
9. Activate 'least priviledge' for permissions
10. Condition statemeent within the IAM role to limit access to known ip addresses or VPC endpoints

## AWS Configurations
1. AWS IAM - least priviledge IAM instance roles & ensure IAM policies are attached only to groups or roles
2. AWS S3
    * Ensure buckets do not allow public READ, READ_ACP, WRITE_ACP, FULL_CONTROL access
    * Limited to only specific IP addresses
    * Buckets do not allow READ access to AWS authenticated users through ACLs
    * Buckets do not allow FULL_CONTROL access to AWS authenticated users
    * Buckets have policy to require server-side and intransit encryption for all objects in bucket
3. AWS NETWORKING
    * NO security groups ingress from 0.0.0.0/0 port 22 and 0.0.0.0/0 port 3389
    * Application Load Balancer with admin service: SSH (TCP:22) not exposed to internet
4. AWS AUDIT AND LOGGING
    * S3 access log enabled
    * CloudTrail enabled in all regions
    * Ensure S3 bucket used to store CloudTrail logs is not public facing
    * Ensure log metric filter and alarm for CloudTrail configuration changes

## Conclusion
1. Misconfiguration can cause tremendous loss
2. Auto-remediation - cloud security posture management solution
3. Use security configurations for manual deployment documentation or be part of the IaC (Infrastructure as Code) automation with DevOps pipelines

Source: https://mk0cloudsecurit0dx2v.kinstacdn.com/wp-content/uploads/2020/03/Lessons_Learned_from_the_Capital_One_Data_Breach.pdf