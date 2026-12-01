# 🎓 DVA-C02: AWS Certified Developer - Associate

[← Exam Practice](../README.md) · **Status:** ✅ Passed · **Exam date:** 2026-11-26 · **Score:** 856 / 1000 (pass 720)

What the exam measures, then how the preparation went: six timed practice attempts,
the topics that kept going wrong, and the real result. No practice questions are kept
here, only scores and lessons in our own words.

## Contents

- [Certification overview](#certification-overview)
- [Journey timeline](#journey-timeline)
- [Practice scores](#practice-scores)
- [Recurring weak topics](#recurring-weak-topics)
- [Real exam result](#real-exam-result)
- [Takeaways](#takeaways)

## Certification overview

Source: the official [AWS Certified Developer - Associate (DVA-C02) exam guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html)
and the [certification page](https://aws.amazon.com/certification/certified-developer-associate/),
summarized in our own words. Check them for the latest version, since AWS revises the
guide from time to time.

### Who it is for

The exam checks that a developer can **build, test, deploy and debug** applications on
AWS: write and tune code that uses AWS services, ship it through CI/CD, keep code and
data secure, and find and fix problems. AWS aims it at people with about a year or more
of hands-on experience building and running applications on AWS, who know at least one
high-level programming language and can work with AWS APIs, the AWS CLI and the SDKs.

Out of scope for the candidate: designing architectures or CI/CD pipelines,
administering IAM users and groups, administering servers and operating systems, and
designing networks.

### Format

| Item | Detail |
|------|--------|
| Questions | 65 in total: 50 scored and 15 unscored (the unscored ones are not marked) |
| Question types | Multiple choice (one correct answer out of four) and multiple response (two or more correct out of five or more) |
| Time | 130 minutes |
| Delivery | A Pearson VUE test center or an online proctored exam |
| Cost | 150 USD, before any local fees or exchange rates |
| Validity | 3 years |
| Guessing | A blank answer counts as wrong, and a wrong answer costs nothing extra, so answer everything |

The guide also says some unscored pretest items may cover emerging topics, such as
AI-assisted development, testing and troubleshooting tools.

### Scoring

- Pass or fail, reported as a **scaled score from 100 to 1000**. The pass mark is **720**.
  Scaling evens out small differences in difficulty between exam forms.
- The model is **compensatory**: only the overall score has to pass, not each domain.
- The score report may add a per-domain classification of strengths and weaknesses.
  AWS warns to read that section-level feedback with care.

### Domains

The task statements are AWS's names; the key services are our own pick from the guide's
skills and its in-scope service list (the guide does not map services to domains).

| Domain | Weight | Task statements | Key services |
|--------|-------:|-----------------|--------------|
| 1. Development with AWS Services | 32% | 1.1 Develop code for applications hosted on AWS · 1.2 Develop code for AWS Lambda · 1.3 Use data stores in application development | Lambda, API Gateway, SQS, SNS, EventBridge, Step Functions, Kinesis, DynamoDB, ElastiCache, S3, SDKs |
| 2. Security | 26% | 2.1 Implement authentication and/or authorization for applications and AWS services · 2.2 Implement encryption by using AWS services · 2.3 Manage sensitive data in application code | IAM, STS, Cognito, KMS, Secrets Manager, Systems Manager Parameter Store |
| 3. Deployment | 24% | 3.1 Prepare application artifacts to be deployed to AWS · 3.2 Test applications in development environments · 3.3 Automate deployment testing · 3.4 Deploy code by using AWS CI/CD services | CloudFormation, SAM, CDK, CodeBuild, CodeDeploy, CodePipeline, Elastic Beanstalk, AppConfig, ECR, Amplify |
| 4. Troubleshooting and Optimization | 18% | 4.1 Assist in a root cause analysis · 4.2 Instrument code for observability · 4.3 Optimize applications by using AWS services and features | CloudWatch (Logs, metrics, alarms), X-Ray, CloudTrail, CloudFront, ElastiCache |

Other in-scope services include EC2, ECS, EKS, RDS, Aurora, EBS, EFS, Elastic Load
Balancing, Route 53, VPC, Athena, OpenSearch Service, AppSync, CodeArtifact, CloudShell,
WAF and Amazon Q Developer.

## Journey timeline

Study material: a DVA-C02 video course with slides, plus this repo's
[hands-on labs](../../labs/README.md) and [mind maps](../../mind_maps/README.md).
Attempt 1 was the course's own practice test; attempts 2 to 6 were
Practice Exams #1 to #5 from a separate Udemy practice-exam set. Each attempt was 65 questions, timed.

| Date | Milestone | Result |
|------|-----------|--------|
| 2026-11-22 | Practice attempt 1 (course practice test), 104 min | 55% |
| 2026-11-23 | Practice attempt 2 (Practice Exam #1), 86 min | 72% |
| 2026-11-24 | Practice attempt 3 (Practice Exam #2), 84 min | 71% |
| 2026-11-25 | Practice attempts 4, 5 and 6 (Practice Exams #3 to #5), 86, 88 and 88 min | 75%, 71%, 78% |
| 2026-11-25 | Self-check quizzes on the recurring topics | 11/12 and 10/12 |
| 2026-11-26 | **Real exam** | ✅ Passed, 856 / 1000 |

## Practice scores

Per-domain and overall percentage of correct answers (rounded), with the raw count in
brackets. The domain question counts differ per attempt because each practice set mixes
the domains differently.

| Attempt | Date | Time | Development | Security | Deployment | Troubleshooting | Overall |
|--------:|------|-----:|------------:|---------:|-----------:|----------------:|--------:|
| 1 | 2026-11-22 | 104 min | 62% (13/21) | 56% (10/18) | 30% (3/10) | 63% (10/16) | **55%** (36/65) |
| 2 | 2026-11-23 | 86 min | 70% (14/20) | 63% (10/16) | 82% (14/17) | 75% (9/12) | **72%** (47/65) |
| 3 | 2026-11-24 | 84 min | 71% (17/24) | 78% (7/9) | 56% (5/9) | 74% (17/23) | **71%** (46/65) |
| 4 | 2026-11-25 | 86 min | 69% (18/26) | 73% (11/15) | 63% (5/8) | 94% (15/16) | **75%** (49/65) |
| 5 | 2026-11-25 | 88 min | 71% (15/21) | 65% (11/17) | 69% (9/13) | 79% (11/14) | **71%** (46/65) |
| 6 | 2026-11-25 | 88 min | 80% (20/25) | 71% (10/14) | 88% (7/8) | 78% (14/18) | **78%** (51/65) |

![DVA-C02 practice scores per attempt, against the ≈72% pass line](images/practice-scores.svg)

The dashed line marks about 72%, the rough equivalent of the 720 pass mark. A practice
percentage is not a scaled score, so the line is only a guide.

## Recurring weak topics

Topics answered wrong in two or more practice attempts, grouped by exam domain. Each line
is the lesson that fixed it, written in our own words.

### Development with AWS Services

- **Elastic Load Balancing**: ALB routes on path, host, header, method, query string and
  source IP; NLB (layer 4) keeps the client IP and handles millions of connections; ALB
  access logs in S3 hold each request's client IP, latency and path.
- **Kinesis Data Streams**: `ProvisionedThroughputExceeded` means a shard's read or write
  limit was hit; on the producer side fix it with retries with backoff, more shards or a
  better-spread partition key; with KCL one worker holds
  each shard's lease, so consumers top out at the shard count.
- **Elastic Beanstalk environments**: need another stage, create another environment;
  anything that must outlive the environment (like RDS) is created outside it and passed
  in through environment variables.
- **SQS**: messages are at most 1 MiB (bigger payloads go to S3 with the Extended Client
  Library); a delay queue holds back new messages, while the visibility timeout hides
  messages already received.
- **ElastiCache**: write to the database, then invalidate the cache key; keep sessions in
  ElastiCache or DynamoDB so new instances (blue/green, scaling) don't lose them.
- **Cognito**: a user pool signs users in and issues JWTs, an identity pool trades them for
  temporary AWS credentials; only user pools have Lambda triggers.
- **EBS and EFS**: an EBS volume lives in one AZ (move it with a snapshot); EFS is the
  shared file system for many instances, with Standard-IA for rarely read files.
- **DynamoDB**: `UpdateItem` creates the item if it is missing; `ConsistentRead` is a read
  parameter only; a slow full-table scan speeds up with a parallel scan.
- **EC2 purchasing**: only a zonal Reserved Instance reserves capacity; Dedicated Instances
  are the cheaper single-tenant option, Dedicated Hosts are for per-socket or per-core
  licensing.

### Security

- **IAM cross-account access**: the trusting account creates a role whose trust policy
  names the other account; role delegation works only within one partition; SCPs and
  permissions boundaries limit permissions but never grant them.
- **Encryption with KMS and S3**: SSE-C requires HTTPS; writing to an SSE-KMS bucket needs
  `kms:GenerateDataKey` and reading needs `kms:Decrypt`; KMS encrypts at most 4 KB
  directly, so larger data uses envelope encryption.
- **CodeCommit authentication**: HTTPS access uses Git credentials generated in IAM, not
  access keys; repositories are encrypted at rest and in transit by default.
- **Secrets in Parameter Store**: store secrets as a `SecureString` parameter and audit
  decryption with CloudTrail.
- **API Gateway authorizers**: a Lambda authorizer handles third-party or custom tokens; a
  Cognito user pool authorizer is for users who live in Cognito.

### Deployment

- **CloudFormation template syntax**: conditions attach to resources and outputs, not to
  parameters; pseudo parameters such as `AWS::Region` are built in; export names are
  unique per Region and imports don't cross Regions; `cloudformation package` uploads local
  code to S3 before `deploy`.
- **CodeDeploy**: on EC2 it does in-place or blue/green (Immutable is a Beanstalk policy);
  `ValidateService` is the hook for checking the deployment worked (the last one you
  script in an in-place deployment); a rollback is a new deployment, with a new
  ID, of the last good revision; `appspec.yml` belongs to CodeDeploy, `buildspec.yml` to
  CodeBuild.
- **Beanstalk deployment policies**: Rolling runs old and new versions side by side at no
  extra cost; Rolling with additional batch pays for one more batch; Immutable and traffic
  splitting launch brand-new instances.

### Troubleshooting and Optimization

- **X-Ray**: no traces at all almost always means missing IAM permissions
  (`xray:PutTraceSegments`, `xray:PutTelemetryRecords`) or no running daemon, not
  sampling; cross-account tracing has the daemon assume a role in the central account.
- **AWS CLI**: paginate with `--max-items` and `--starting-token` (`--page-size` only splits
  the calls); `--dry-run` checks permissions without running the action.
- **RDS**: a Multi-AZ DB instance's standby serves no reads and is replicated synchronously; a
  cross-Region read replica covers disaster recovery; storage autoscaling handles a disk
  that is running out.

## Real exam result

| Item | Result |
|------|--------|
| Date | 2026-11-26 |
| Outcome | ✅ Pass |
| Scaled score | **856 / 1000** (pass mark 720) |
| Development with AWS Services | Meets Competencies |
| Security | Meets Competencies |
| Deployment | Meets Competencies |
| Troubleshooting and Optimization | Meets Competencies |

AWS reports each domain only as "Meets Competencies" or "Needs Improvement", with no
per-domain percentage. No domain came back as Needs Improvement.

## Takeaways

- **Review every wrong answer, not just the score.** After each attempt, every miss was
  tagged with its domain, topic and mistake pattern, and got a one-line lesson in our own
  words.
- **Name the mistake pattern.** In attempt 1, the 29 misses split into 13 missing service
  details, 9 confused similar services, and 7 picks of a more complex option than needed.
  Knowing the pattern shows what to fix: facts, comparisons, or the habit of
  over-engineering.
- **Track recurring topics.** A topic missed in two or more attempts was flagged, and
  several near-identical misses did repeat, for example IAM partitions, extra Beanstalk
  environments, CodeCommit Git credentials, SecureString with CloudTrail, CodeDeploy
  rollbacks and SSE-C over HTTPS. Short self-check quizzes on these topics (11/12 and
  10/12) checked that the lessons stuck.
- **Mark uncertain questions.** From attempt 3 on, uncertain answers were marked for
  review. A wrong answer that was not marked is "confident but wrong", the most dangerous
  kind, and deserves the most attention.
- **A plateau is not the end.** Practice scores sat at 71% to 75% for four attempts before
  reaching 78% on the last one, and the real exam came in well above the pass mark at
  856.
- **Pace improves with practice.** The first attempt took 104 minutes; the rest took 84 to
  88 minutes, well inside the 130-minute limit.
