# 🎓 CLF-C02: AWS Certified Cloud Practitioner

[← Exam Practice](../README.md) · **Status:** ✅ Passed · **Exam date:** 2025-11-27 · **Score:** 805 / 1000 (pass 700)

What the exam measures, and the real result. This was my first AWS certification. I
didn't track practice attempts for it, so unlike the
[DVA-C02 page](../DVA-C02/README.md) there is no practice history here, only the
overview and the score report.

## Certification overview

Source: the official [AWS Certified Cloud Practitioner (CLF-C02) exam guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html)
and the [certification page](https://aws.amazon.com/certification/certified-cloud-practitioner/),
summarized in our own words. Check them for the latest version, since AWS revises the
guide from time to time.

### Who it is for

The foundational AWS exam checks a broad understanding of the AWS Cloud, whatever your
job role. A passing candidate can:

- explain the value of the cloud;
- describe the shared responsibility model and the Well-Architected Framework;
- follow basic security practices;
- understand how AWS pricing and billing work;
- pick the right core compute, network, database and storage service for a common use
  case.

AWS aims it at people with up to about six months of exposure to AWS, which includes
people outside technical roles.

Out of scope for the candidate: coding, designing cloud architectures, troubleshooting,
implementation, and load or performance testing.

### Format

| Item | Detail |
|------|--------|
| Questions | 65 in total: 50 scored and 15 unscored (the unscored ones are not marked) |
| Question types | Multiple choice (one correct answer out of four) and multiple response (two or more correct out of five or more) |
| Time | 90 minutes |
| Delivery | A Pearson VUE test center or an online proctored exam |
| Cost | 100 USD, before any local fees or exchange rates |
| Validity | 3 years; passing an Associate or Professional exam also renews it |
| Guessing | A blank answer counts as wrong, and a wrong answer costs nothing extra, so answer everything |

### Scoring

- Pass or fail, reported as a **scaled score from 100 to 1000**. The pass mark is **700**.
  The Associate exams need 720.
- The model is **compensatory**: only the overall score has to pass, not each domain.
- The score report adds a per-domain classification (Meets Competencies or Needs
  Improvement). AWS warns to read that section-level feedback with care.

### Domains

The task statements are AWS's names; the key services are our own pick from the guide's
in-scope service list (the guide does not map services to domains).

| Domain | Weight | Task statements | Key services |
|--------|-------:|-----------------|--------------|
| 1. Cloud Concepts | 24% | 1.1 Define the benefits of the AWS Cloud · 1.2 Identify design principles of the AWS Cloud · 1.3 Understand the benefits of and strategies for migration to the AWS Cloud · 1.4 Understand concepts of cloud economics | Well-Architected Tool, migration services (DMS, Application Migration Service) |
| 2. Security and Compliance | 30% | 2.1 Understand the AWS shared responsibility model · 2.2 Understand AWS Cloud security, governance, and compliance concepts · 2.3 Identify AWS access management capabilities · 2.4 Identify components and resources for security | IAM, IAM Identity Center, Organizations, KMS, Shield, WAF, GuardDuty, Inspector, Security Hub, Artifact, CloudTrail, Config |
| 3. Cloud Technology and Services | 34% | 3.1 Define methods of deploying and operating in the AWS Cloud · 3.2 Define the AWS global infrastructure · 3.3 Identify AWS compute services · 3.4 Identify AWS database services · 3.5 Identify AWS network services · 3.6 Identify AWS storage services · 3.7 Identify AWS AI/ML services and analytics services · 3.8 Identify services from other in-scope AWS service categories | EC2, Lambda, ECS/EKS, RDS, Aurora, DynamoDB, VPC, Route 53, CloudFront, S3, EBS, EFS, SageMaker AI, Athena, SQS, SNS |
| 4. Billing, Pricing, and Support | 12% | 4.1 Compare AWS pricing models · 4.2 Understand resources for billing, budget, and cost management · 4.3 Identify AWS technical resources and AWS Support options | Budgets, Cost Explorer, Cost and Usage Reports, Trusted Advisor, AWS Support plans |

## Real exam result

| Item | Result |
|------|--------|
| Exam date | 2025-11-27 |
| Scaled score | **805 / 1000** (pass mark 700) |
| Result | ✅ Pass |

| Domain | Weight | Result |
|--------|-------:|--------|
| 1. Cloud Concepts | 24% | Meets Competencies |
| 2. Security and Compliance | 30% | Meets Competencies |
| 3. Cloud Technology and Services | 34% | Meets Competencies |
| 4. Billing, Pricing, and Support | 12% | Meets Competencies |

AWS reports only this two-level result for each domain, not a percentage.
