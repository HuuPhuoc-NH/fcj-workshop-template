---
title: "Blog 1"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS CONTINUUM FOR CODE VULNERABILITIES

AWS Continuum for code vulnerabilities helps discover, validate, prioritize, and recommend remediation for vulnerabilities in source code. Its key value is that it combines source code with AWS environment context to evaluate which findings are actually exploitable and which ones create the greatest business impact.

## Why AWS Continuum is useful

Real projects can produce a large number of security findings. If a team handles every alert only according to scanner severity, it may spend time on low-impact issues while missing a vulnerability close to sensitive data or a critical service. Continuum adds context about resources, identities, network paths, and attack paths so teams can focus on the risks that matter most.

## The workflow

1. Connect a code source from GitHub, GitLab, or Amazon S3.
2. Create an environment that defines the code scope and analysis context.
3. Scan the source and collect candidate findings.
4. Analyze the code path, configuration, and environment to validate exploitability.
5. Create an issue with evidence, impact, blast radius, and remediation guidance.
6. Generate a patch or pull request for the team to review, test, and approve before merging.

## Main components

### Code integrations

A code integration connects Continuum to a source repository or bucket. The screenshots show GitHub and Amazon S3 as possible sources. Separating an integration from an environment makes it possible to manage a source once and reuse it in an appropriate analysis scope.

### Environments

An environment groups source code, scan configuration, and application context. It has its own monitoring status, scan frequency, and findings or issues. This is where the team follows the process from an initial scan through remediation.

### AWS collector

The AWS collector gathers context from the AWS account, such as resources, network configuration, and identity relationships. This lets Continuum assess whether a vulnerable path can actually reach a sensitive resource.

## Findings versus issues

A finding is an initial result produced by a scanner. After Continuum evaluates exploitability and impact in the target environment, an eligible finding can become an issue. An issue contains richer information such as severity, evidence, exploitability, impact, and remediation.

This distinction prevents the team from treating every alert as an equally serious incident. Engineers can prioritize issues that have been validated and have a clear attack path.

## Proof and risk assessment

The issue details view includes proof and risk assessment. Proof explains whether the conclusion is supported by source analysis or a validation run. Risk assessment shows exploitability, likelihood, impact, validation status, and blast radius.

This is more useful than a single score because reviewers can understand why the issue received its rating and which part of the system needs to change.

## Remediation through pull requests

When Continuum identifies a suitable fix, it can generate a patch and open a pull request in the connected repository. The change may update a dependency, modify application code, or adjust configuration. A generated patch does not automatically mean that the vulnerability is fixed.

The team should still review the diff, run tests, assess the impact, and merge according to the project workflow. This preserves human approval while reducing the time from discovery to remediation.

## Conclusion

AWS Continuum turns security work into a contextual loop: discover, prioritize, validate, and remediate. The main lesson for me is that security should not be separated from architecture and operations. A vulnerability can only be assessed properly when it is considered together with the code, identities, network, and AWS resources used by the application.

## Illustrations

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-01.jpg" alt="AWS Continuum Code vulnerabilities overview" style="width: 100%; max-width: 1100px; height: auto;">
<figcaption>Figure 1: AWS Continuum Code vulnerabilities overview.</figcaption>
</figure>

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-02.jpg" alt="AWS Continuum environment overview" style="width: 100%; max-width: 1100px; height: auto;">
<figcaption>Figure 2: Environment monitoring and status.</figcaption>
</figure>

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-03a.jpg" alt="AWS Continuum issue details part 1" style="width: 100%; max-width: 1100px; height: auto; display: block;">
<img src="/fcj-workshop-template/images/blogs/blog1-03b.jpg" alt="AWS Continuum issue details part 2" style="width: 100%; max-width: 1100px; height: auto; display: block;">
<img src="/fcj-workshop-template/images/blogs/blog1-03c.jpg" alt="AWS Continuum issue details part 3" style="width: 100%; max-width: 1100px; height: auto; display: block;">
<figcaption>Figure 3: Issue details, analysis evidence, and remediation shown as one continuous capture.</figcaption>
</figure>

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-04.jpg" alt="AWS Continuum findings list" style="width: 100%; max-width: 1100px; height: auto;">
<figcaption>Figure 4: Findings reported by Continuum.</figcaption>
</figure>

## References

- [AWS Continuum for code vulnerabilities](https://docs.aws.amazon.com/continuum/latest/userguide/code-vulnerabilities.html)
- [Getting started with code vulnerabilities](https://docs.aws.amazon.com/continuum/latest/userguide/cv-getting-started.html)
