# What is Guard Duty?

1. A continous security monitoring service
2. Analyzes and processes data sources: VPC Flowlogs, Aws CloudTrail, CloudTrail S3 event logs and DNS Logs
3. Threat intelligence feeds (IPs and domains) and machine learning to identify malicious and unauthorized activity in your AWS environment


## Concepts and Terminoloy
1. Enable GuardDuty and associate accounts; become administrator
2. Admin can configure GD as well as view and manage GD findings
3. AWS account cannot be a GD admin and member account at the same time
4. AWS account can only accept one membership invitation

*All GuradDuty findings are associated with a detector, which is an object that represents the GuardDuty Service*

5. Data source - origin or location of a set of data
6. Finding - a potential security issue
7. Suppression Rule - rules allow you to create specific combinations of attributes to suppress findings
8. Trusted Ip List - a list of trusted Ips
9. Threat List - A list of known malicious IP addresses

## Data Sources
1. CloudTrail Event Logs 
    * history of AWS API calls, AWS SDKs, CLI tools, higher level services
    * CloudTrail _ identify users and accounts called services, source IP addressees and when calls occurred
    * GuardDuty analyzes CloudTrail Event logs through independent and duplicate stream of events

**GuardDuty on Global Events - events recorded in Region where occurred - enable Guard Duty in All Regions**

2. CloudTrail Management Events
    * Control plane events
        * configure security
        * rules for routing data
        * setting up logging

3. CloudTrail S3 Data Events
    * Data plane events 
        * Example: GetObject, ListOject, etc

4. VPC Flowlogs
    * Information about the ip traffic gong to and from EC2 network interfaces in your VPC

5. DNS logs
    * Access and process AWS DNS resolvers for EC2 instance


## GuardDuty Findings
1. View and manage Findings on the console or by using GD CLI or API operations
2. Each GD Finding is assigned a severity level determined by AWS security engineers currently set between 1.0 and 8.9. - 0 and 9.0 are reserved
    * Low = attempted suspicious acitivity that did not compromised network
    * Medium = activity that deviates from normally observed behavior
    * High = resource in question has been compromised and is actively being used for unauthorized purposes

3. Finding Aggregation - if detects new activity will update original finding with new data

## Finding Types
1. By resource type:
    * EC2 instances
    * IAM Findng types
    * S3 finding types


## Managing Findings
1. Filtering findings
2. Suppression Rules
3. Trusted Ip List and threat list
4. Export Findings
5. Custom responses to GuardDuty Findings

## GuardDuty Intergrations
1. Security Hub - helps you check environment against security best practices
2. Collects data from across AWS accounts, services, and 3rd party parnter products
3. Security issues are tracked as Findings
4. Once intergrated, GuardDuty sends all of the findings it generates to Security Hub (ASFF)
5. On average latency = 5 minutes
6. View your findings in Security Hub
7. AWS Security Finding Format (ASFF)
8. GuardDuty Finding Type and ASFF
9. TTP are 'mapped" inside TYPE name for ASFF

Source:https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html

VIDEO: https://www.youtube.com/watch?v=czsuZXQvD8E