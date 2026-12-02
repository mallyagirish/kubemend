# Design: KM011 Automounted Service Account Token

## Approach

Add one rule class, `AutomountedServiceAccountToken`, in
`engine/kubemend_engine/rules/security.py`, alongside KM006-KM010. It is
a pod-level rule: unlike the container security-context rules it reads
one field from the pod spec and emits at most one finding per workload.

- **id**: `KM011`
- **severity**: `medium` — the token is only abusable after a container
  compromise and only within the service account's RBAC scope, but the
  fix is free for workloads that never call the API.
- **title**: "Service account token automounted"
- **explanation**: plain English, matching the tone of KM006-KM010:
  every pod gets an API token by default; a compromised container can
  present it to the API server; workloads that do not call the API
  should not carry credentials they never use.

## Detection

`check(ctx)` reads `ctx.pod_spec.get("automountServiceAccountToken")`.
Any value other than `False` (absent, `true`) yields one finding with
`field_path` set to the pod spec path plus `.automountServiceAccountToken`
(use the pod-spec path helper the existing pod-level code uses, e.g. the
host-namespace rule's path handling in `HostNamespacesEnabled`).

## Fix

`apply_fix(ctx, finding)` sets
`ctx.pod_spec["automountServiceAccountToken"] = False` and returns
whether the value changed, following the `apply_fix` contract in
`rules/base.py`.

## Registration and tests

- Register the class where KM006-KM010 are registered
  (`rules/__init__.py` / `RULES_BY_ID` construction).
- Fixtures under `tests/fixtures/`, named after the existing KM0xx
  fixtures' convention: one violating Deployment, one compliant
  Deployment.
- Tests in `tests/test_rules.py` style: detection on both fixtures and
  a fix test asserting the patched pod spec carries the field set to
  `false` and nothing else changed.
- Add KM011 to the README rule table.
