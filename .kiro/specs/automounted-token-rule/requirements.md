# Requirements: Automounted Service Account Token Rule (KM011)

## Introduction

KubeMend's security batch (KM006-KM010) covers the container security
context, but not the pod's API credentials. By default, Kubernetes mounts
a service account token into every pod, even when the workload never
calls the API. A compromised container can use that token to query or
attack the API server. KM011 flags workloads that leave the token
automounted and patches them to opt out.

## Glossary

- **Workload**: a Pod, Deployment, StatefulSet, DaemonSet, ReplicaSet,
  Job, or CronJob document.
- **Finding**: one rule violation in one workload, citing an exact field
  path.
- **Patch**: a unified diff that, applied to the scanned file, resolves
  one or more findings.

## Requirements

### Requirement 1: Detection

**User story:** As an engineer, I want KubeMend to flag pods that
automount a service account token so that I can remove API credentials
my workloads do not need.

#### Acceptance criteria

1. WHEN a workload's pod spec does not set
   `automountServiceAccountToken: false`, THE SYSTEM SHALL produce one
   KM011 finding for that workload, citing the pod spec's
   `automountServiceAccountToken` field path.
2. WHEN a workload's pod spec sets `automountServiceAccountToken: false`,
   THE SYSTEM SHALL NOT produce a KM011 finding for that workload.
3. THE SYSTEM SHALL evaluate the setting at pod-spec level only; a
   container-level field does not exist for this setting.
4. THE SYSTEM SHALL apply this rule to every workload kind the loader
   already discovers, including CronJob job templates.

### Requirement 2: Fix

**User story:** As an engineer, I want the fix generated for me so that
opting out is a one-line, reviewable patch.

#### Acceptance criteria

1. WHEN the fix is applied, THE SYSTEM SHALL set
   `automountServiceAccountToken: false` in the workload's pod spec,
   creating the field if absent and leaving every other field unchanged.
2. WHEN the field is already `false`, THE SYSTEM SHALL report no change
   for that workload.

### Requirement 3: Tests and registration

#### Acceptance criteria

1. THE SYSTEM SHALL register KM011 in the rule registry so it runs in
   default scans and can be selected by ID.
2. THE SYSTEM SHALL include fixtures covering: a Deployment without the
   field (one finding), a Deployment with the field set to `false` (no
   finding), and the fix output for the first fixture.
3. THE SYSTEM SHALL include unit tests for detection and for the fix,
   following the pattern of the existing rule tests.
