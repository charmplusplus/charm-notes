# AWS EC2 — machine reference (cross-project)

First recorded 2026-12-16, before any instance was started. Lines marked
UNVERIFIED are plans or recollections, not yet checked against the account.
Keep project status out of this file.

## Account and access

- Illinois-managed AWS account (Kale's, provisioned through CSL). Console
  login: `https://aws.illinois.edu` > "Log in to AWS" > NetID password and Duo
  > SAML role page offering `Admins` and `Prisma`; pick `Admins`. There is no
  IAM Identity Center, so `aws configure sso` does not apply. Command-line
  login method: not yet set up.
- **This is the account Aditya Bhosale's charm-aws runs used** (seen in the
  console 2026-12-16): it holds an IAM user `aditya` with an access key, 29
  AMIs named `charm-*` (ucx, lci, gpu, arm, charm4py variants), one VPC with
  two subnets (one named `efa-az1`, the other the subnet hard-coded in his
  `aws.py`), and one stopped t3.large instance named `charm`. Those resources
  are his: read them, do not modify or delete them.
- EC2 vCPU quotas in us-east-2 are already raised (2026-12-16): Standard
  on-demand 768, Standard spot 512, HPC on-demand 192, G/VT on-demand 128,
  G/VT spot 128, P on-demand 192. No quota request is needed for the first
  milestones.
- Spend before
  this work started: $3.35 month to date on 2026-12-16, $2.31 in November
  (AMI snapshot storage, inferred).
- Console trap: `get_page_text` through the Chrome extension returns "Unable
  to load content" on EC2 and VPC console pages although the page renders;
  read those pages from screenshots. Service Quotas, IAM and Billing pages
  return text.
- Home region: **us-east-2** (Kale, 2026-12-16; also the default of Aditya
  Bhosale's `charmplusplus/charm-aws` tool).
- Credentials live only in `~/.aws` and `~/.ssh` on the laptop. Never in a
  repository, an agent prompt, a log or a document. Kale runs the login or
  `aws configure` step himself in a Terminal window; sessions never print a
  key or a token.
- Laptop tooling: the venv `~/software/aws/venv` (Python 3.12) holds
  `boto3` 1.45 and AWS CLI 1.46 (`~/software/aws/venv/bin/aws`). There is no
  system-wide `aws` command on the Mac.

## Cost rules (Kale, 2026-12-16)

- Monthly cap **$100** to begin with (Kale, 2026-12-16; to be raised once
  the workflow is trusted). Two budgets watch it: the university's "Default
  budget" ($100, alerts at 80% and 300% of actual cost) and `charm-dev`
  ($100, created 2026-12-16 from the console's monthly-cost template: alerts
  at 85% and 100% of actual cost and at 100% forecast). A budget only sends
  email; it does not stop instances.
- Development runs use small instances without EFA (LCI over tcp), as
  Aditya's runs did; EFA instances only for the runs that measure EFA.
- Per-run limit **$25**: ask Kale before any run estimated above it, and
  before any p4d or p5 instance.
- Every instance is started by a script that records it, and carries the tags
  `project=charm-dev` and `owner=claude-aws-session`.
- A session ends by stopping or terminating what it started and checking with
  `describe-instances` filtered on those tags. No instance runs overnight
  without Kale's word.
- Report the spend at each milestone.

## Cluster tool

Plain EC2 driven by boto3 scripts (Kale, 2026-12-16), not AWS ParallelCluster:
the ssh fan-out launch does not end the job when a host leaves, which
shrink/expand needs later. Security groups allow ssh from Kale's address and
traffic inside the group only; no public endpoints.

## Instance types (UNVERIFIED until checked in us-east-2)

- EFA-capable CPU candidates: hpc7a, c6in, c7gn (c7gn is aarch64).
- GPU candidates: g4dn, g5, p4d, p5. Which sizes support EFA: to be checked
  with `aws ec2 describe-instance-types --filters Name=network-info.efa-supported,Values=true`.

## Image, toolchain, build, launch, traps

Not yet written: filled in as the first 2-node EFA run is set up.
