# ☁️ AWS Learning

[![CI](https://github.com/hoans-swe/aws-learning/actions/workflows/ci.yml/badge.svg)](https://github.com/hoans-swe/aws-learning/actions/workflows/ci.yml)

<p>
  <a href="https://www.credly.com/badges/fdf79091-e59b-43f7-bf97-eb83848092e5"><img src="https://images.credly.com/size/220x220/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" width="120" alt="AWS Certified Cloud Practitioner badge"></a>
  <a href="https://www.credly.com/badges/c6dd8b4c-bda0-43e6-b2d3-d0f68158ef24"><img src="https://images.credly.com/size/220x220/images/b9feab85-1a43-4f6c-99a5-631b88d5461b/image.png" width="120" alt="AWS Certified Developer – Associate badge"></a>
</p>

My study repository for everything AWS — visual mind maps, quick-recall
cheatsheets, and hands-on labs. It started with the Solutions Architect Associate
(SAA-C03) course, then grew with the Developer Associate (DVA-C02) course, and will
keep collecting notes from every new AWS course I take. Along the way I earned the
**AWS Certified Cloud Practitioner** and **AWS Certified Developer – Associate**
certifications (badges above); the [Exam Practice](exam_practices/README.md) section
records each one.

Content is organized **by AWS service, not by course**: when a new course covers a
service again, its notes extend the same mind map, cheatsheet, or lab series.

📖 **Read it as a website:** <https://hoans-swe.github.io/aws-learning/> (searchable, with
[interactive mind maps](https://hoans-swe.github.io/aws-learning/mind-maps/)).

## 📚 What's inside

| Section | What it is | Start here |
|---------|-----------|-----------|
| 🧠 [Mind Maps](mind_maps/) | Markdown mind maps for **17 topic areas** (EC2, S3, VPC, IAM, …), interactive on the website — the big picture | [mind_maps/README.md](mind_maps/README.md) |
| 📒 [Cheatsheets](cheatsheets/) | One-page service summaries for fast exam recall | [cheatsheets/README.md](cheatsheets/README.md) |
| 🧪 [Labs](labs/) | Step-by-step console & CLI labs (EC2, IAM, S3, CloudFront, SQS, SNS, Kinesis, Data Firehose, CloudWatch, X-Ray, Lambda, DynamoDB, API Gateway, CloudFormation) | [labs/README.md](labs/README.md) |
| 📝 [Exam Practice](exam_practices/) | My certification journeys — what each exam covers, practice scores and the result (no practice questions) | [exam_practices/README.md](exam_practices/README.md) |
| 🧩 [Templates](templates/) | Reusable doc templates + house style (for humans & LLMs) | [templates/README.md](templates/README.md) |

## 🗂️ Repository structure

```text
aws-learning/
├── cheatsheets/       # Quick service summaries (exam recall)
├── config/            # Lint configs (cfn-lint, yamllint, markdownlint)
├── exam_practices/    # Certification journeys: exam overview, practice scores, result
├── labs/              # Hands-on labs (Objectives → Steps → Verify → Cleanup)
│   ├── ec2/
│   ├── iam/
│   ├── s3/
│   ├── cloudfront/
│   ├── cloud_formation/   # Infrastructure-as-Code templates + lab
│   └── shared_assets/      # Screenshots referenced by the labs
├── mind_maps/         # Markdown mind maps (markdown/) + diagrams (images/); xminds/ = archived XMind, not used
└── templates/         # Reusable doc templates (lab, cheatsheet, note, …)
```

## 🚀 Getting started

**Just browsing?** Start with the [mind maps](mind_maps/README.md) for the big
picture, skim the relevant [cheatsheet](cheatsheets/README.md), then do the
matching [lab](labs/README.md).

**Running the CloudFormation labs?** You'll need the [AWS CLI](https://aws.amazon.com/cli/)
configured (`aws configure`). Then:

```bash
make deploy TEMPLATE=ec2-only STACK=ec2-only-lab   # create
make delete STACK=ec2-only-lab                      # tear down
```

> 💸 Labs create real, billable resources. Every lab ends with a **🧹 Cleanup**
> section — always run it.

## 🛠️ Local development

This repo is linted in CI (CloudFormation, YAML, Markdown, links). To run the
same checks locally:

```bash
make install   # installs cfn-lint, yamllint, pre-commit + git hooks
make lint      # cfn-lint + yamllint + markdownlint
```

| Command | Does |
|---------|------|
| `make validate` | Lint CloudFormation templates (`cfn-lint`) |
| `make yaml` | Lint all YAML (`yamllint`) |
| `make markdown` | Lint all Markdown (`markdownlint`) |
| `make lint` | All of the above |
| `make site` | Build the website into `_site/` (needs `pip install -r requirements-docs.txt` and Node) |
| `make serve` | Preview the website locally with live reload |

## ✍️ Adding content

New lab, cheatsheet, or note? Copy the matching file from [`templates/`](templates/)
(see the [authoring guide](templates/README.md)) so it follows the house style — TOC,
breadcrumb, metadata, cleanup — then run `make lint`.

## 🎯 Courses & coverage

| Course | Status | What it added |
|--------|--------|---------------|
| **CLF-C02** — Cloud Practitioner | 🏆 [Passed](exam_practices/CLF-C02/README.md) | Passed before the notes here were written; its exam overview and result are in Exam Practice |
| **SAA-C03** — Solutions Architect Associate | ✅ Studied | Mind maps (all 16 topics), cheatsheets, EC2 / IAM / S3 / CloudFront labs |
| **DVA-C02** — Developer Associate | 🏆 [Passed](exam_practices/DVA-C02/README.md) | Deeper Lambda, DynamoDB and API Gateway theory and a new CI/CD mind map; SQS, SNS, Kinesis, Data Firehose, CloudWatch, X-Ray, Lambda, DynamoDB, API Gateway and CloudFormation labs |
| *Next AWS courses* | 🔜 Planned | Added here as I study them |

## 📖 Sources

The notes are based on these Udemy courses and practice exams, plus the official
[AWS documentation](https://docs.aws.amazon.com/), which is used to check and correct facts.
Everything here is rewritten in my own words with my own examples; diagrams are drawn
by me, not copied from course material.

| Source | Author | Type | Exam |
|--------|--------|------|------|
| [AWS Architecting: The Ultimate Course (Tiếng Việt)](https://www.udemy.com/course/aws-architecting/) | Viet Tran | Video course (in Vietnamese) | SAA-C03 |
| [Ultimate AWS Certified Solutions Architect Associate](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03) | Stéphane Maarek | Video course | SAA-C03 |
| [Practice Exams &#124; AWS Certified Solutions Architect Associate](https://www.udemy.com/course/practice-exams-aws-certified-solutions-architect-associate) | Stéphane Maarek, Abhishek Singh | Practice exams | SAA-C03 |
| [Ultimate AWS Certified Developer Associate DVA-C02](https://www.udemy.com/course/aws-certified-developer-associate-dva-c01/) | Stéphane Maarek | Video course | DVA-C02 |
| [Practice Exams &#124; AWS Certified Developer Associate](https://www.udemy.com/course/aws-certified-developer-associate-practice-tests-dva-c01) | Stéphane Maarek, Abhishek Singh | Practice exams | DVA-C02 |
| [6 Practice Exams &#124; AWS Certified Cloud Practitioner CLF-C02](https://www.udemy.com/course/practice-exams-aws-certified-cloud-practitioner/) | Stéphane Maarek, Abhishek Singh | Practice exams | CLF-C02 |

---

*Personal study notes — not affiliated with or endorsed by Amazon Web Services.*
