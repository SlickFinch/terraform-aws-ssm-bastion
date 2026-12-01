# Changelog

## v1.2.0

- Fix: the Auto Scaling group now points at the launch template's latest version number, not `$Latest`. A new AMI creates a new template version, which changes the group, so the instance refresh replaces the instance as the README says. Before, the group's settings never changed, no refresh ran, and the instance kept its first AMI. The next apply after the upgrade changes the group and replaces the instance once.

## v1.1.0

- Add `egress_tcp_ports`. When set, the bastion may reach `egress_cidr_blocks` only on those TCP ports, with one rule per pair of CIDR and port. The default, `null`, keeps the v1.0.0 rule that allows every protocol, so existing callers see no change.

## v1.0.0

- First release. Creates an SSM port-forwarding bastion: an Auto Scaling group of 0 or 1 from `terraform-aws-modules/autoscaling/aws`, a launch template with no public IP, no key pair and IMDSv2, an instance role with `AmazonSSMManagedInstanceCore`, and an egress-only security group.
- Needs AWS provider 6.56 or later, because the autoscaling module does.
