# Security Audit Report

## Section 1: Network Security
- [x] Screenshot: Web Server Security Group inbound rules.
<img width="1920" height="962" alt="Pasted Graphic 3" src="https://github.com/user-attachments/assets/99b9c658-8a6b-453d-b18f-02febcd58a7f" />

---

- [x] Screenshot: Public Subnet Network ACL inbound AND outbound rules.
<img width="1920" height="960" alt="Pasted Graphic 4" src="https://github.com/user-attachments/assets/8687080a-34f4-4a90-bb5a-83bef0ce3c4f" />
<img width="1920" height="962" alt="Pasted Graphic 5" src="https://github.com/user-attachments/assets/6969d3f5-83ab-4be7-a69e-084f85cc2e91" />

---

- [x] Screenshot: EC2 instance security configuration showing the custom security group attached.
<img width="1920" height="957" alt="Pasted Graphic 6" src="https://github.com/user-attachments/assets/44c44936-24b2-488f-8adb-cb50f321e25b" />

---

- [x] Screenshot: VPC Subnet configuration showing the custom Network ACL attached.
<img width="1920" height="954" alt="Pasted Graphic 7" src="https://github.com/user-attachments/assets/3aab2d2b-024d-4990-8c61-43ad3c5b0320" />

---

## Section 2: Identity and Access Management
- [x] Screenshot: IAM Users list showing all four custom users.
<img width="1920" height="961" alt="Pasted Graphic 8" src="https://github.com/user-attachments/assets/06c99b18-cfa9-435d-8b8d-c9622503b503" />

---

- [x] Screenshot: IAM Groups list showing membership of the Local Area Times Tech Team.
<img width="1920" height="959" alt="Pasted Graphic 9" src="https://github.com/user-attachments/assets/92627244-1433-4b8e-9a2c-eb77050a31dd" />

---

- [x] Screenshot & JSON text: Permission contents of Cloud Technician Policy.
<img width="1920" height="963" alt="Pasted Graphic 10" src="https://github.com/user-attachments/assets/6f276be4-08b8-423a-b261-37ee396a1ab0" />

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "s3:*",
                "lambda:*",
                "ec2:*",
                "sqs:*"
            ],
            "Resource": "*"
        }
    ]
}
```

---

- [x] Screenshot & JSON text: Permission contents of Management Policy.
<img width="1920" height="963" alt="Pasted Graphic 11" src="https://github.com/user-attachments/assets/f77413d7-75ea-4202-b161-cb0e2a75492a" />

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "ec2:GetIpamResourceCidrs",
                "ec2:GetIpamPoolCidrs",
                "ec2:GetImageBlockPublicAccessState",
                "ec2:GetEbsEncryptionByDefault",
                "sqs:ReceiveMessage",
                "lambda:GetFunctionConfiguration",
                "ec2:GetRouteServerPropagations",
                "s3:GetStorageLensGroup",
                "lambda:GetProvisionedConcurrencyConfig",
                "ec2:GetEbsDefaultKmsKeyId",
                "ec2:GetRouteServerAssociations",
                "ec2:GetIpamPrefixListResolverVersions",
                "ec2:GetIpamDiscoveredResourceCidrs",
                "lambda:GetAlias",
                "sqs:ListMessageMoveTasks",
                "s3:GetBucketWebsite",
                "lambda:GetEventSourceMapping",
                "s3:GetMultiRegionAccessPoint",
                "s3:GetObjectAttributes",
                "s3:GetAccessGrantsInstanceResourcePolicy",
                "s3:GetObjectLegalHold",
                "s3:GetBucketNotification",
                "s3:DescribeMultiRegionAccessPointOperation",
                "s3:GetReplicationConfiguration",
                "lambda:GetFunctionCodeSigningConfig",
                "ec2:GetPasswordData",
                "ec2:GetAssociatedIpv6PoolCidrs",
                "lambda:GetFunctionConcurrency",
                "s3:GetObjectAnnotation",
                "ec2:GetSpotPlacementScores",
                "lambda:GetDurableExecution",
                "ec2:GetAwsNetworkPerformanceData",
                "ec2:GetIpamDiscoveredAccounts",
                "s3:GetStorageLensDashboard",
                "s3:GetLifecycleConfiguration",
                "s3:GetInventoryConfiguration",
                "s3:GetBucketTagging",
                "s3:GetAccessPointPolicyForObjectLambda",
                "ec2:GetNetworkInsightsAccessScopeAnalysisFindings",
                "ec2:ExportClientVpnClientCertificateRevocationList",
                "lambda:ListTags",
                "ec2:GetSecurityGroupsForVpc",
                "s3:GetAccessGrantsInstance",
                "s3:GetMultiRegionAccessPointPolicyStatus",
                "ec2:GetActiveVpnTunnelStatus",
                "ec2:GetIpamDiscoveredPublicAddresses",
                "s3:GetDataAccess",
                "s3:GetObjectVersionAnnotationForReplication",
                "s3:GetBucketVersioning",
                "s3:GetAccessPointConfigurationForObjectLambda",
                "ec2:GetCapacityManagerMetricData",
                "ec2:GetIpamAddressHistory",
                "s3:GetMultiRegionAccessPointRoutes",
                "s3:GetStorageLensConfiguration",
                "s3:GetAccountPublicAccessBlock",
                "lambda:GetMicrovmImageVersion",
                "ec2:GetDeclarativePoliciesReportSummary",
                "s3:GetBucketCORS",
                "ec2:GetManagedPrefixListAssociations",
                "ec2:GetInstanceTpmEkPub",
                "lambda:GetCodeSigningConfig",
                "s3:GetObjectVersion",
                "ec2:GetInstanceUefiData",
                "s3:GetObjectVersionTagging",
                "ec2:GetSnapshotBlockPublicAccessState",
                "ec2:ExportClientVpnClientConfiguration",
                "ec2:GetHostReservationPurchasePreview",
                "s3:GetStorageLensConfigurationTagging",
                "ec2:GetConsoleScreenshot",
                "lambda:GetCapacityProvider",
                "s3:GetObjectAcl",
                "s3:GetBucketObjectLockConfiguration",
                "s3:GetIntelligentTieringConfiguration",
                "ec2:GetLaunchTemplateData",
                "s3:GetAccessGrantsInstanceForPrefix",
                "ec2:GetSerialConsoleAccessStatus",
                "s3:GetObjectVersionAnnotation",
                "s3:GetObjectVersionAcl",
                "ec2:GetIpamPrefixListResolverRules",
                "ec2:GetEnabledIpamPolicy",
                "lambda:GetMicrovmImageBuild",
                "s3:GetBucketPolicyStatus",
                "sqs:GetQueueUrl",
                "s3:GetAccessGrantsLocation",
                "s3:GetObjectRetention",
                "ec2:GetManagedPrefixListEntries",
                "s3:GetJobTagging",
                "ec2:ExportVerifiedAccessInstanceClientConfiguration",
                "lambda:GetFunctionRecursionConfig",
                "lambda:GetFunctionScalingConfig",
                "lambda:GetFunctionUrlConfig",
                "sqs:GetQueueAttributes",
                "ec2:GetNetworkInsightsAccessScopeContent",
                "ec2:GetReservedInstancesExchangeQuote",
                "s3:GetObject",
                "s3:GetBucketMetadataTableConfiguration",
                "s3:DescribeJob",
                "s3:GetAnalyticsConfiguration",
                "s3:GetObjectVersionForReplication",
                "s3:GetAccessPointForObjectLambda",
                "ec2:GetImageAncestry",
                "ec2:GetResourcePolicy",
                "lambda:GetDurableExecutionState",
                "s3:GetAccessPoint",
                "ec2:GetDefaultCreditSpecification",
                "lambda:GetLayerVersion",
                "s3:AllowVendedLogDeliveryForResource",
                "ec2:StartDeclarativePoliciesReport",
                "s3:GetBucketLogging",
                "s3:GetAccessGrant",
                "ec2:GetCapacityReservationUsage",
                "s3:GetAccelerateConfiguration",
                "lambda:GetAccountSettings",
                "sqs:ListQueueTags",
                "ec2:GetSubnetCidrReservations",
                "lambda:GetLayerVersionPolicy",
                "s3:GetObjectVersionAttributes",
                "s3:GetBucketPolicy",
                "ec2:GetConsoleOutput",
                "lambda:GetNetworkConnector",
                "s3:GetEncryptionConfiguration",
                "s3:GetObjectVersionTorrent",
                "s3:GetBucketRequestPayment",
                "ec2:GetFlowLogsIntegrationTemplate",
                "s3:GetAccessPointPolicyStatus",
                "lambda:GetRuntimeManagementConfig",
                "lambda:GetDurableExecutionHistory",
                "s3:GetObjectTagging",
                "s3:GetMetricsConfiguration",
                "s3:GetBucketOwnershipControls",
                "s3:GetBucketPublicAccessBlock",
                "sqs:ListQueues",
                "s3:GetBucketAbac",
                "s3:GetMultiRegionAccessPointPolicy",
                "s3:GetAccessPointPolicyStatusForObjectLambda",
                "ec2:GetCoipPoolUsage",
                "ec2:GetAllowedImagesSettings",
                "lambda:GetFunction",
                "s3:GetBucketAcl",
                "ec2:GetAssociatedEnclaveCertificateIamRoles",
                "s3:GetObjectTorrent",
                "sqs:ListDeadLetterSourceQueues",
                "lambda:GetMicrovm",
                "lambda:GetMicrovmImage",
                "lambda:GetFunctionEventInvokeConfig",
                "ec2:GetCapacityManagerAttributes",
                "ec2:GetCapacityManagerMetricDimensions",
                "ec2:GetIpamPrefixListResolverVersionEntries",
                "s3:GetBucketLocation",
                "s3:GetAccessPointPolicy",
                "ec2:GetRouteServerRoutingDatabase",
                "lambda:GetPolicy"
            ],
            "Resource": "*"
        }
    ]
}
```

---

- [x] Screenshot: Group permissions showing the assignment of the Cloud Technician Policy.
<img width="1920" height="961" alt="Pasted Graphic 12" src="https://github.com/user-attachments/assets/43a1d8da-3465-4d2f-b923-41646acbe24f" />

---

- [x] Screenshot: User permissions showing the assignment of the Management Policy to the Editor and Manager.
<img width="1920" height="962" alt="Pasted Graphic 13" src="https://github.com/user-attachments/assets/749ae078-b78b-494a-afdf-cd34d46edfe3" />

---

## Section 3: Backend & Serverless Security
- [x] Screenshot & JSON text: Permission contents of the SQS queue resource policy.
<img width="1920" height="963" alt="Pasted Graphic 14" src="https://github.com/user-attachments/assets/fc4ebc5c-2389-4115-aa52-6a9a0db6fea9" />

```json

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Statement1",
      "Effect": "Allow",
      "Principal": {
        "Service": "apigateway.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:us-east-1:377611739564:LocalAreaTimesNewsQueue",
      "Condition": {
        "ArnLike": {
          "aws:SourceArn": "arn:aws:execute-api:<region>:<account-id>:<api-id>/*"
        }
      }
    }
  ]
}
```

---

- [x] Screenshot & JSON text: Permission contents of the LocalAreaTimesNewsUpdaterFunctionPolicy (Custom Lambda policy).

<img width="1920" height="963" alt="Pasted Graphic 15" src="https://github.com/user-attachments/assets/510820f0-5af5-4378-b6b7-2305359ab8ef" />

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "sqs:DeleteMessage",
                "s3:GetObject",
                "sqs:ReceiveMessage",
                "elasticfilesystem:ClientMount",
                "sqs:GetQueueAttributes",
                "elasticfilesystem:ClientWrite"
            ],
            "Resource": [
                "arn:aws:sqs:us-east-1:377611739564:LocalAreaTimesNewsQueue",
                "arn:aws:s3:::udacity-377611739564/*",
                "arn:aws:elasticfilesystem:us-east-1:377611739564:file-system/fs-00c0b8c97dc24508b"
            ]
        }
    ]
}
```

---

- [x] Screenshot: Lambda configuration page showing the function using the new LocalAreaTimesNewsUpdaterFunctionRole.
<img width="1920" height="961" alt="Pasted Graphic 16" src="https://github.com/user-attachments/assets/baefdd94-d793-4907-b683-2e1e7ca494c7" />
<img width="1920" height="962" alt="Pasted Graphic 17" src="https://github.com/user-attachments/assets/33a4d4a7-af8e-4a70-89cf-0403f44dd159" />

---

## Section 4: Proof of Functionality
- [x] Screenshot: The index.html webpage showing a successfully published news item (headline + image) submitted after all security controls were applied.
<img width="1920" height="926" alt="Local Arca Times" src="https://github.com/user-attachments/assets/2150c848-c90b-49db-a6f9-bec90ee2cade" />

> **_NOTE:_**
> The first images are not loading anymore, because the s3-presigned URLs generated in the Lambda (`LocalAreaTimesNewsUpdater` -> `s3.generate_presigned_url(...)`) are only valid for **1 hour** (3600 seconds).
> When i took the Screenshot, the presigned urls of the first images are not valid anymore.
> 

--- 

- [x] Screenshot: The contents of the /uploads folder inside your S3 bucket.
<img width="1920" height="962" alt="Pasted Graphic 19" src="https://github.com/user-attachments/assets/997aaf98-20ea-4f2d-a7e9-e54120da6327" />

---

## Section 5: VPN Configuration
- [x] Screenshot: Configuration of the Virtual Private Gateway (VGW).
<img width="1920" height="960" alt="Pasted Graphic 20" src="https://github.com/user-attachments/assets/4a74747b-7095-4cac-8b28-32ba37cb540e" />

---

- [x] Screenshot: Configuration of the Customer Gateway (CGW).
<img width="1920" height="960" alt="Pasted Graphic 21" src="https://github.com/user-attachments/assets/604e9713-d46a-499f-9b0f-afde5820a28e" />

---

- [x] Screenshot: Configuration of the Site-to-Site VPN connection.
<img width="1920" height="962" alt="Pasted Graphic 22" src="https://github.com/user-attachments/assets/27b33bf9-26db-4bab-959a-272bc12b01f2" />


