---
title: Identity and Access Management
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# Identity and Access Management

## IAM Fundamentals

### Overview

- Manages access to AWS services and resources securely.
- Global Service (users, groups, roles, policies are global).

### Identities (Users, Groups, Roles)

- **Users**
    - End users (people, applications) needing long-term credentials. Have password for Console access, Access Keys for programmatic access (CLI/SDK).
- **Groups**
    - ![IAM groups: Alice and Bob are in Developers, Charles is in Developers and Audit Team, David is in Audit Team and Operations, Edward is in Operations, and Fred is in no group](../images/IAMGroups.png)
    - Collections of IAM Users. Cannot contain other groups. Simplifies permission management by assigning policies to groups.
    - Example: a user can belong to several groups (e.g. Developers, Audit Team, Operations); a user may also belong to no group.
- **Roles**
    - Intended to be assumed by trusted entities (Users, AWS Services, Applications, other AWS accounts). Provide temporary security credentials. Do not have standard long-term credentials like passwords or access keys.
        - Use Cases: Granting AWS service permissions (e.g., EC2 Role, Lambda Role), Cross-Account Access, Identity Federation.

### How the Components Relate

- ![IAM components: policies attach to user groups (best practice), directly to users (avoid) and to roles; users are members of groups; users and AWS services assume a role with sts:AssumeRole when its trust policy allows them; users call AWS with long-term credentials and role sessions with temporary credentials](../images/IAMComponents.png)
- **Policy → group → user**: attach policies to the **group**, users inherit them; attaching directly to a user works but does not scale.
- **Policy → role**: a role needs **two** policies → permissions policy (**WHAT**) + trust policy (**WHO** can assume it).
- **User or AWS service → role**: they **assume** it (`sts:AssumeRole`) and get **temporary** credentials; a group cannot assume a role, its members can.

### Identity vs Principal

- **Identity** = an IAM object you **create in your account** and attach **identity-based policies** to: **user**, **group**, **role**.
- **Principal** = **whoever makes a request** to AWS (or is named in a policy's `Principal` element) and can be **authenticated**.
    - A principal does not have to live in your account: another AWS account, an AWS service, a federated user, everyone (`*`).
- Overlap and difference:
    - IAM **user** → identity **and** principal (signs requests with its own credentials).
    - IAM **role** → identity; the principal is the **role session** created when someone assumes it.
    - IAM **group** → identity but **not a principal**: it never makes requests and **cannot** appear in `Principal`.
- Rule of thumb: **identity = who you manage in IAM**, **principal = who is calling / who a policy allows**.

### Principal Types

- Used in the `Principal` element of **resource-based policies** (bucket policy, KMS key policy, SQS/SNS policy, **role trust policy**). Identity-based policies have **no** `Principal`.
- **AWS account / root**: `"AWS": "arn:aws:iam::111122223333:root"` or `"AWS": "111122223333"` → **the whole account**; that account's admins then delegate with their own IAM policies.
- **IAM user**: `"AWS": "arn:aws:iam::111122223333:user/alice"`.
- **IAM role**: `"AWS": "arn:aws:iam::111122223333:role/orders-api-role"` → any session of that role.
- **Role session (assumed-role)**: `"AWS": "arn:aws:sts::111122223333:assumed-role/orders-api-role/alice-session"` → one specific session.
- **AWS service**: `"Service": "lambda.amazonaws.com"` (also `ec2.amazonaws.com`, `ecs-tasks.amazonaws.com`, `s3.amazonaws.com`…).
- **Federated user** (web identity / SAML): `"Federated": "cognito-identity.amazonaws.com"`, `"Federated": "accounts.google.com"`, `"Federated": "arn:aws:iam::111122223333:saml-provider/CorpAD"`.
- **Federated user session** (`GetFederationToken`): `"AWS": "arn:aws:sts::111122223333:federated-user/bob"`.
- **Everyone (anonymous)**: `"Principal": "*"` or `"AWS": "*"` → public; always narrow it with `Condition` (e.g. `aws:SourceVpce`, `aws:PrincipalOrgID`).
- **Not allowed**: IAM **groups**, wildcards inside ARNs (`role/orders-*`) → use `"*"` + a `Condition` on `aws:PrincipalArn` instead.
- `NotPrincipal` exists (everyone except…) but is rarely recommended.

### Trust Relationship (Trust Policy)

- Every role has a **trust policy** (shown as **Trust relationships** tab in the console) = a **resource-based policy on the role**.
    - Answers **WHO can assume** the role: `Principal` + `Action: sts:AssumeRole` (or `sts:AssumeRoleWithWebIdentity`, `sts:AssumeRoleWithSAML`).
    - Optional `Condition`: `sts:ExternalId` (third-party access), `aws:MultiFactorAuthPresent`, `aws:PrincipalOrgID`…
- The role's **permissions policies** (identity-based) answer **WHAT** the session can do.
- Both must allow:
    - Not trusted → `AssumeRole` fails (`AccessDenied` on `sts:AssumeRole`).
    - Trusted but no permissions → assume works, then calls fail.
- **Cross-account**: role in account B trusts account A **and** A's user/role needs an identity policy allowing `sts:AssumeRole` on that role ARN (both sides).
    - If B trusts `arn:aws:iam::A:root`, B trusts **account A's admins** to decide which of A's principals may assume it.
- **Service roles**: trust a service principal (Lambda, EC2 via **instance profile**, ECS tasks, CodeBuild…); the person attaching it needs `iam:PassRole`.
- Common exam trap: "role exists with the right permissions but the service cannot use it" → fix the **trust policy**.
- ![Role orders-api-role: trust policy lets lambda.amazonaws.com call sts:AssumeRole; permissions policy lets the session put and get items in DynamoDB Orders; both checks must pass](../images/IAMTrustPolicy.png)

### Permissions

- **Policies**
    - JSON documents defining permissions. Attached to Users, Groups, or Roles (Identity-based) or Resources (Resource-based).
        - Structure: Version, Statement (containing Sid, Effect, Principal, Action, Resource, Condition).
        - `Effect`: Allow or Deny.
        - `Action`: API calls allowed/denied (e.g., `s3:GetObject`, `ec2:RunInstances`).
        - `Resource`: ARN(s) the actions apply to.
        - `Principal`: (Mainly in Resource-based policies) The user, account, service, or entity allowed/denied access.
        - `Condition`: Optional criteria for policy enforcement (e.g., time, source IP, MFA status).

### Security Features

- **Multi-Factor Authentication (MFA)**: Recommended for enhanced security.
- **Password Policy**: Enforce password complexity and rotation rules.

### Programmatic Access

- **AWS CLI**: Manage AWS services via command line.
- **AWS SDK**: Manage AWS services programmatically within applications.
- **Access Keys**: Long-term credentials (Access Key ID & Secret Access Key) used for CLI/SDK access.

### Auditing

- **IAM Credential Report**: Lists all account users and the status of their credentials.
- **IAM Access Advisor**: Shows service permissions granted to a user/role and when those services were last accessed.

## Advanced IAM Concepts

### Resource-based Policies

- Attached directly to resources (e.g., S3 Buckets, SQS Queues, SNS Topics).
- Specify `Principal` allowed/denied access.
- Enables cross-account access without roles; the principal retains their original permissions.

### IAM Policy Evaluation Logic

- Explicit **Deny** in any applicable policy (Identity, Resource, SCP, Permissions Boundary, Session) always overrides any **Allow**.
- If no explicit Deny, an explicit **Allow** is required from all applicable policy types (SCP, Resource, Identity, Permissions Boundary, Session).
- If no explicit Allow matches, access is implicitly denied.
- **Three possible results** for every request:
    - **Explicit deny**: a `"Effect": "Deny"` statement matches → final, nothing can override it.
    - **Explicit allow**: a `"Effect": "Allow"` statement matches (and no Deny).
    - **Implicit deny**: nothing matches → **default for everything**; every request starts here.
- **Two families of policies**:
    - **Grants**: identity-based, resource-based (and legacy ACLs) → the only ones that can turn implicit deny into allow.
    - **Guardrails**: SCP, RCP (resource control policies, Organizations), permissions boundary, session policy → set a **maximum**, never grant; if absent they do not limit.
- **Request context** AWS evaluates: principal, action, resource, environment (IP, time, MFA, tags…) → conditions are matched against it.
- **Same account**:
    - Allow in **either** the identity-based **or** the resource-based policy is enough (union), then guardrails filter it.
    - Nuance: a resource policy Allow naming the **IAM user** or **role session ARN** directly is not limited by the permissions boundary / session policy (naming the **role ARN** is).
- **Cross-account**: the caller's account must allow (identity policy) **and** the resource's account must allow (resource policy); a Deny on either side wins.
- **Worked examples** (alice in account `111122223333`, bucket `orders-data`):
    - Identity policy allows `s3:GetObject`, no bucket policy, no SCP → **allow**.
    - Same, but the OU's SCP only allows `ec2:*` → **implicit deny** (SCP guardrail has no Allow for S3).
    - Identity policy allows `s3:*`, permissions boundary allows only `s3:GetObject` → `GetObject` **allow**, `PutObject` **implicit deny**.
    - Identity policy allows `s3:*`, bucket policy denies `s3:DeleteObject` for everyone → delete **explicit deny**.
    - Role session created with a session policy allowing only `s3:ListBucket` → even with an admin role, only list works.
- Debug tips: `AccessDenied` messages often say **which policy type** denied it (e.g. "…with an explicit deny in a service control policy"); test with the **IAM Policy Simulator**; decode encoded messages with `sts decode-authorization-message`.
- ![Grants vs guardrails: identity-based and resource-based policies (and legacy ACLs) can grant; SCPs, RCPs, permissions boundaries and session policies only limit; any explicit Deny wins](../images/IAMGrantsGuardrails.png)
- ![IAM policy evaluation: an explicit Deny in any policy denies; otherwise SCPs must allow, then a same-account resource-based policy Allow is enough, otherwise the identity-based policy, the permissions boundary and the session policy must each allow, or the request is implicitly denied](../images/IAMPolicyEvaluation.png)

### IAM Conditions

- Add logic to policies based on request context.
- Examples: `aws:SourceIp`, `aws:RequestedRegion`, `aws:MultiFactorAuthPresent`, `aws:PrincipalOrgID` (restrict access to principals within an AWS Organization).

### IAM Permission Boundaries

- Advanced feature for Users and Roles (not Groups).
- Uses a managed policy to define the *maximum* permissions an entity can have.
- Effective permissions = Intersection of Identity Policy AND Permissions Boundary (and other applicable policies like SCPs).
- Use Cases: Delegate limited admin tasks, prevent privilege escalation.

### Cross-Account Access

- **Using IAM Roles**
    - Create a role in Account B trusting Account A. User in Account A assumes the role, getting Account B permissions (and losing Account A permissions temporarily).
    - Done with **STS `AssumeRole`** (see AWS STS below).
- **Using Resource-based Policies**
    - Resource in Account B explicitly grants access to Principal in Account A via its policy. Principal keeps their Account A permissions.

### IAM Policies + S3 Bucket Policies

- **Identity-based** policies attach to users, groups, roles; **bucket policies** attach to the bucket.
- For a principal calling a bucket in the **same account**, AWS evaluates the **union** of both.
    - Any explicit **Deny** (in either) → denied.
    - Else an **Allow** in **either** one is enough → allowed.
    - Nothing allows → implicit deny.
- Cross-account is stricter: both the caller's IAM policy **and** the bucket policy must allow.
- ![Four cases of an EC2 role policy combined with a bucket policy: explicit Deny always wins, otherwise any Allow is enough](../images/IAMBucketPolicyUnion.png)

### Dynamic Policies (Policy Variables)

- Problem: give every user their own `home/<user>/` prefix in a bucket → one policy per user does **not scale**.
- Solution: **one** policy with the variable `${aws:username}`, resolved at request time.
    - `"Resource": "arn:aws:s3:::orders-team-files/home/${aws:username}/*"`
    - `s3:ListBucket` with condition `"s3:prefix": ["home/${aws:username}/*"]`.
- Other variables: `${aws:PrincipalTag/team}`, `${aws:userid}`, `${aws:SourceIp}`.

### Inline vs Managed Policies

- **AWS managed**: written and **updated by AWS** (new services/APIs added); good for admins and power users; cannot edit.
- **Customer managed** (**best practice**): reusable on many principals, **versioned** with rollback (up to 5 versions), central change control.
- **Inline**: embedded in **one** principal (strict 1:1); **deleted with the principal**; use only for a strict one-off.

### Passing a Role to a Service (`iam:PassRole`)

- Many services need a role **handed to them once at setup**, then the service **assumes** it: EC2 instance profile, Lambda execution role, ECS task role, CodePipeline service role…
- The person configuring it needs **`iam:PassRole`** on that role ARN (often with `iam:GetRole` to view it).
    - Scope it: `Resource` = specific role ARNs, condition `iam:PassedToService` = e.g. `lambda.amazonaws.com`.
- A role can only be passed to a service its **trust policy** allows (`"Principal": {"Service": "lambda.amazonaws.com"}`).
- Prevents privilege escalation: a dev cannot attach an admin role to their own Lambda.
- ![Developer passes orders-api-role to a Lambda with iam:PassRole; Lambda later assumes it to write to DynamoDB](../images/IAMPassRole.png)

## AWS STS (Security Token Service)

### Overview

- Issues **temporary, limited** credentials: access key ID + secret key + **session token** + **expiration**.
- Course: up to 1 h by default; `AssumeRole` session is **15 min – 1 h** by default (role max session can be raised to 12 h).
- Global endpoint `sts.amazonaws.com` plus regional endpoints (recommended for latency).

### Main APIs

- **`AssumeRole`**: assume a role in **your account or another account**.
- **`AssumeRoleWithSAML`**: credentials for users signed in through a **SAML 2.0** IdP (e.g. corporate AD FS).
- **`AssumeRoleWithWebIdentity`**: credentials for users from an **OIDC** IdP (Google, Facebook, Login with Amazon…).
    - AWS recommends **Cognito Identity Pools** instead.
- **`GetSessionToken`**: temporary creds for an IAM user or root, typically **with MFA**.
- **`GetFederationToken`**: temporary creds for a federated user (proxy app calls it on their behalf).
- **`GetCallerIdentity`**: who am I? → account, user/role ARN of the caller (needs no permission).
- **`DecodeAuthorizationMessage`**: decode the encoded message of an `AccessDenied` error.

### Assuming a Role

- Create the role (same or other account); its **trust policy** = which principals may assume it.
- Caller runs `aws sts assume-role --role-arn … --role-session-name …` → temp creds.
- While using them, the caller has **only the role's permissions** (not their own).
- Cross-account: the role's trust policy names the other account; that account must also allow `sts:AssumeRole` to its users.
- ![Dev account user calls STS AssumeRole, STS checks the prod role trust policy, returns temporary credentials, the user then calls S3 in prod](../images/STSAssumeRole.png)

### STS with MFA

- Call **`GetSessionToken`** with `--serial-number` (MFA device) + `--token-code`.
- Protect sensitive actions with condition `"Bool": {"aws:MultiFactorAuthPresent": "true"}`.
- Returns access key ID, secret key, session token, expiration → put them in a CLI profile.

## IAM Best Practices

### General

- Never use **root** credentials day to day; enable **MFA** on root.
- **Least privilege**: each user/group/role gets only what it needs; never `"Action": "s3:*"`-style wildcards without reason.
- Watch API calls (especially **denied** ones) in **CloudTrail**.
- Long-term access keys only on a **personal machine** or **on-premises server**; on-prem servers should prefer **STS temporary credentials** (e.g. IAM Roles Anywhere).

### Roles

- Each **EC2 instance**, **Lambda function**, **ECS task** (`ECS_ENABLE_TASK_IAM_ROLE=true`), **CodeBuild project** gets its **own role**.
- **One role per application / function** - do not share roles between apps.

### Cross-Account Access

- Create a role in the target account, trust the source account, use **STS `AssumeRole`** → temporary creds (15 min – 1 h).

## AWS Organizations

### Overview

- Central management for multiple AWS accounts. Global service.

### Benefits

- Consolidated Billing, volume discounts, central policy management (SCPs), automated account provisioning.

### Structure

- **Management Account**: The primary payer account, manages the organization.
- **Member Accounts**: Other accounts within the organization.
- **Organizational Units (OUs)**: Group accounts for easier policy management (e.g., by environment, business unit).

### Service Control Policies (SCPs)

- Centrally control maximum permissions for accounts in the organization. Applied at Root, OU, or Account level.
- Act as guardrails, *restricting* permissions (do not grant permissions). IAM policies are still needed to grant permissions within accounts.
- Affect all principals (including root user) in member accounts; do *not* apply to the Management Account.
- Evaluated based on hierarchy; explicit Deny overrides Allow.
- Example hierarchy
    - ![SCP hierarchy: the root has FullAWSAccess and the management account is never affected; OU Sandbox denies S3, so account A, which also denies EC2, has no S3 and no EC2 and account B has no S3; under OU Workloads, OU Test allows only EC2 for account D and OU Prod accounts E and F can do everything](../images/IAMSCPHierarchy.png)

## AWS IAM Identity Center (formerly AWS SSO)

### Overview

- Centralized Single Sign-On (SSO) service for AWS accounts and business applications.

### Functionality

- Provides a user portal to access assigned AWS accounts (via Permission Sets) and integrated applications (SAML 2.0).

### Attribute-Based Access Control (ABAC)

- Can use user attributes from the identity source to control access within Permission Sets.

### Identity Sources

- Built-in Identity Center directory.
- External Identity Providers (IdP): Microsoft Active Directory (via AWS Managed AD or AD Connector), Azure AD (Entra ID), Okta, etc.

### Permission Sets

- Define AWS access levels using collections of IAM policies. Created centrally in Identity Center.
- Assigned to Users/Groups for specific AWS accounts within the Organization. Identity Center manages the underlying IAM Roles in target accounts.

## AWS Directory Service

### Overview

- Managed services for using Microsoft Active Directory or AD-compatible directories on AWS.

### What is Microsoft Active Directory (AD)?

- Directory database on **Windows Server (AD Domain Services)**: users, computers, printers, file shares, security groups.
- **Centralized** account and permission management; logins checked by a **Domain Controller**.
- Objects grouped in **trees**; a group of trees = a **forest**.

### Integration

- Used as an identity source for IAM Identity Center.

### Services

- **AWS Managed Microsoft AD**: Fully managed AD hosted on AWS. Supports trust relationships with on-prem AD.
    - Users managed **in AWS**; supports **MFA**; two-way **trust** → users of either side can log in to the other.
- **AD Connector**: Proxy service to connect to an existing on-premise AD for authentication. Users remain managed on-prem.
    - Just a **gateway** (no cache, no users stored in AWS); supports **MFA**.
- **Simple AD**: Standalone, AD-compatible directory. Does not support trust relationships.
    - Cheap, basic; **cannot join** an on-prem AD → use when there is **no** on-prem AD.

## AWS Control Tower

### Overview

- Service to easily set up and govern a secure, compliant, multi-account AWS environment using best practices.

### Orchestration

- Leverages Organizations, Identity Center, Service Catalog, Config, CloudTrail.

### Features

- **Landing Zone**: Automates the creation of a baseline multi-account environment.
- **Guardrails**: High-level governance rules applied across accounts:
    - *Preventive Guardrails*: Use SCPs to enforce restrictions (e.g., disallow actions in specific regions).
    - *Detective Guardrails*: Use AWS Config rules to detect non-compliance (e.g., unencrypted S3 buckets, untagged resources).
- **Compliance Dashboard**: Centralized view of account compliance status against guardrails.
