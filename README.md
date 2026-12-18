# Finch Technology Solutions

We help small and midsize businesses get their cloud
infrastructure into code: reviewed, repeatable, and secure.

**What we do:** Infrastructure as code and cloud automation
on AWS and Azure, delivered as fixed-scope projects.

## Reference implementations

Built in a sandbox to show how we work.

**Available now**

- **Cloud Health Check and Auto-remediation**: a read-only scan
  of what's in code, what was built by hand, and what's risky,
  plus event-driven fixes for common misconfigurations
  - [cloud-health-check](https://github.com/finchtechnology/cloud-health-check):
    the scanner, the AWS and Azure remediation functions, and
    real before-and-after reports
- **ClickOps to Code**: console-built AWS and Azure infrastructure
  imported into Terraform without rebuilding, findings fixed in
  code, and drift detection that opens an issue
  - [clickops-to-terraform](https://github.com/finchtechnology/clickops-to-terraform):
    the messy starting point, the raw import, the refactored
    code, and the findings
- **Modules and Pipelines**: tested modules, plan on PR,
  approval-gated apply, no stored secrets
  - [terraform-modules-aws-azure](https://github.com/finchtechnology/terraform-modules-aws-azure):
    six versioned Terraform modules for AWS and Azure, each with
    mocked and real-deploy tests
  - [infra-pipelines](https://github.com/finchtechnology/infra-pipelines):
    reusable GitHub Actions workflows that plan on every pull
    request and apply after approval, signing in with OIDC

## Work with us

Start with a Health Check: [finchtechsolutions.com](https://finchtechsolutions.com)
Email: contact@finchtechsolutions.com
