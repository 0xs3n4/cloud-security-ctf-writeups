# Cloud Security CTF Write-ups

Write-ups for the cloud-security challenges and labs I've worked through — the ones I had time to
document. Organised by platform; each lab lives in its own folder with a `README.md`.

> **Spoiler policy:** write-ups avoid publishing raw flag values and real credentials. They focus on the
> method, the mistakes, and the reasoning — not on handing out answers.

## Platforms

| Platform | Lab | Category | Status |
|---|---|---|---|
| [Pwned Labs](pwned-labs/) | [AWS S3 Enumeration Basics](pwned-labs/aws-s3-enumeration-basics/) | AWS · S3 · Enumeration | ✅ |
| [Pwned Labs](pwned-labs/) | [Identify the AWS Account ID from a Public S3 Bucket](pwned-labs/identify-aws-account-id-from-public-s3-bucket/) | AWS · S3 · Recon | ✅ |
| [Cloud Security Championship](cloud-security-championship/) | [Perimeter Leak](cloud-security-championship/perimeter-leak/) | AWS · Data Perimeter | ✅ |
| [Cloud Security Championship](cloud-security-championship/) | [Contain Me If You Can](cloud-security-championship/contain-me-if-you-can/) | Container Escape | ✅ |
| [Infinity Learning](infinity-learning/) | [S3 Object Brute-Forcing (Elastic)](infinity-learning/s3-object-brute-forcing/) | Defensive · Detection | ✅ |

## Structure

```
<platform>/
  <lab>/
    README.md      # the write-up
    images/        # screenshots (optional)
```

## Tools

Some of these were solved with tools I build and maintain — notably
**[s3mbura](https://github.com/0xs3n4/s3mbura)**, a condition-aware S3 security auditor that started life
during the Pwned Labs S3 enumeration lab in this repo.
