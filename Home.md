# Welcome to DriftShield

DriftShield is a customer-hosted tool for detecting AWS EBS configuration
drift. Its read-only runner compares observed volume settings with an
approved baseline, shows what changed, and records the evidence used to
confirm recovery.

## Current status

The dedicated AWS EBS pilot implementation is merged. The supported pilot
covers one customer-hosted deployment, one AWS account, and one region.
Each deployment requires customer acceptance before production activation.

## Start here

- [Install and operate DriftShield](https://github.com/SiddharthSoumya/DriftShield/blob/main/docs/operations.md)
- [Set up the EBS collector](https://github.com/SiddharthSoumya/DriftShield/blob/main/docs/infrastructure.md#enrolled-ebs-pilot-runner)
- [Review and resolve findings](https://github.com/SiddharthSoumya/DriftShield/blob/main/docs/drift-operations.md)
- [Run pilot acceptance and recovery checks](https://github.com/SiddharthSoumya/DriftShield/blob/main/docs/pilot-acceptance.md)
- [Browse all technical documentation](https://github.com/SiddharthSoumya/DriftShield/tree/main/docs)
- [Report a bug or request an improvement](https://github.com/SiddharthSoumya/DriftShield/issues)