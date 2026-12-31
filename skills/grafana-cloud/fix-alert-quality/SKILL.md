---
name: fix-alert-quality
license: Apache-2.0
description: >
  Fix Grafana Cloud Alert Optimizer quality findings with gcx. Use when asked to
  remediate non-compliant alert rules, add missing policy-required labels or
  annotations, or clear enforced alert quality findings. Not for editing the
  quality policy or investigating why an alert is firing.
compatibility: Requires a configured gcx context and Grafana Cloud with alert quality filters and pagination enabled.
---

# Fix Alert Quality Findings

Use one explicit gcx context throughout (`$context`). Confirm the target and scope if unclear. Apply live changes only when the user asks for remediation, not when they ask for findings or a plan. This workflow covers alerting rules, including paused rules, but not recording rules.

## 1. Read the policy and collect a complete work list

Check `gcx alert quality list --help`. If the command is missing, stop and ask for a gcx version that provides it. The stack needs `alerting.ruleQuality` and an endpoint that supports filters and pagination.

```bash
gcx --context "$context" resources get alert-rule-quality-policies/default -o json
gcx --context "$context" alert quality list --all -o json
```

`default` is the org policy; when there is an applicable team policy, read it by team UID using the same resource type. If the policy kind cannot be resolved, use `gcx resources list-types --no-schema -o json` in the same context and look for `AlertRuleQualityPolicy` in `alertrulequality.alerting.grafana.app`; use its advertised plural. If the policy cannot be read, disclose that and use the findings' `enforced` flags rather than guessing requirements.

Scope the findings query only as requested. `--team` takes a team UID and includes folders that inherit the team's ownership; `--folder` takes the exact, case-sensitive full folder path. For remediation, apply requested missing-field, label, and enforcement restrictions locally to the saved findings rather than using `--missing`, `--label`, or `--enforcement`: edits can move a rule out of those filters. Keep the original target UIDs and requested fields fixed. Never expand the write scope to resolve another finding; if an out-of-scope requirement blocks a write, ask first.

Save the full response before changing anything. Require a zero exit status, a `gcx.list` envelope with an `items` array, `metadata.truncated: false`, and an item count equal to `metadata.counts.total` (the **filtered** match count), with unique, nonempty `ruleUID`s. Stop without edits on an error, a partial result even with `--all`, or uncertain scope. Retry a read if appropriate; do not make a work list from a partial response. `metadata.context` contains unfiltered totals and an optional compliance score, not a completeness check.

## 2. Plan per rule, starting with enforced findings

Use `ruleUID` and `folderUID` to identify rules; use `findings[].kind`, `key`, and `enforced` to identify missing fields. Handle rules with enforced findings first. If an enforced field cannot be safely filled, defer the whole rule rather than submit a write still missing it. Do not edit an unknown finding kind.

An absent or empty `managerKind` is a candidate for Grafana remediation, not proof it is unmanaged. Any nonempty value goes to **Fix at source**. For value inference, read siblings once per affected folder:

```bash
gcx --context "$context" alert rules list --folder "$folder_uid" --limit 0 -o json
```

Here `--folder` takes a UID, and `--limit 0` removes the list's cap on groups. Flatten each group's `rules` and keep other `type: alerting` rules with that `folderUid`. Check the missing key in the sibling `labels` or `annotations`:

- For rule-specific values such as a runbook URL or symptom summary, ask for the correct value. Do not copy one from a sibling.
- Infer a shared value only if at least three siblings carry it, they are at least half the eligible siblings, and every sibling carrying the key agrees on a usable value.
- With sparse or conflicting evidence, offer a clearly evidence-based suggestion if there is one, but wait for confirmation. If the sibling read failed or no usable evidence exists, ask for a value. Never invent or write placeholders.

## 3. Check current ownership and routing

```bash
gcx --context "$context" resources get "alertrules/$rule_uid" -o json
```

Check this is the expected `AlertRule` in the expected folder. Check its current metadata: a nonempty `grafana.app/managedBy`, `grafana.app/managerId`, or `grafana.com/provenance` annotation overrides an empty findings `managerKind`. If the rule is managed or ownership is uncertain, do not write to Grafana.

Only labels need the routing check. From `spec.notificationSettings`, treat `SimplifiedRouting` with a receiver as direct routing; labels can still affect grouping and silences. With no settings, read the default policy; with `type: NamedRoutingTree`, read `routingTree` by name:

```bash
gcx --context "$context" alert notification-policies get -o json
gcx --context "$context" alert routing-trees get "$tree_name" -o json
```

For policy-routed rules, compare the effective routes and receivers before and after the proposed labels together, accounting for nested matchers and `continue`. Show the routing impact and ask for explicit batch approval even if the receivers would not change. If settings, tree, or impact cannot be verified, defer those labels. Apply the same gate to label edits at source.

## 4. Apply an update to an existing rule only

Require Grafana 13.4.0 or a newer release that includes [alert rule update preconditions](https://github.com/grafana/grafana/pull/137918), or confirmation that the deployment has that fix. The findings command alone does not establish write safety. If unsure, report the proposed edits without applying them.

Use the discovered rule `apiVersion` (`rules.alerting.grafana.app/v0alpha1` or `rules.alerting.grafana.app/v1beta1`), `metadata.namespace`, and `metadata.name` from step 3. Validate the name against the finding's `ruleUID`. Fetch the raw object from that exact path immediately before preparing the write:

```bash
rule_path="/apis/$api_version/namespaces/$namespace/alertrules/$rule_uid"
gcx --context "$context" api "$rule_path" -o json
```

Recheck ownership, scope, routing assumptions, and key absence against that snapshot. Stop and re-plan if anything relevant changed. Copy the full snapshot to a fresh temporary JSON file (`$updated_rule`); add only the approved or confidently inferred missing keys under `spec.annotations` and `spec.labels` in one update per rule. Never replace an existing key, even if its value is empty. Compare the payload with the snapshot before sending it: only those additions may differ. The exact nonempty `metadata.uid` and `metadata.resourceVersion` from that snapshot must remain in the payload. The `metadata.uid` is the object identity, not the finding's `ruleUID`.

```bash
gcx --context "$context" api "$rule_path" --method PUT --data "@$updated_rule" -o json
```

Treat every failed request as unverified. A stale write returns a conflict; a deleted rule can return not found or conflict, depending on storage. Do not retry the write automatically, substitute a new version into the old payload, or create a missing rule. Re-read and re-plan instead. Use neither `gcx resources push` nor server dry-run as a substitute: push is an upsert that refreshes the version, and alert-rule dry-run is not guaranteed safe across backends. Remove temporary rule files when done.

## 5. Fix at source

Use the manager, folder, group, title, and UID to locate the exact provisioning definition (for example a Terraform `grafana_rule_group`, Kubernetes manifest, or classic provisioning payload). If remediation was requested and the workspace source is an unambiguous match, add only the missing keys using the same value and routing checks. If no source matches or several do, report **Fix at source** with the rule identifiers and missing fields. Do not deploy, apply, commit, push, or write a managed rule through Grafana. A workspace edit is pending rollout, not a live fix.

## 6. Recheck and report

Rerun `gcx alert quality list --all -o json` with the original context and scope, and apply the same completeness checks as in step 1. Compare by `ruleUID`, finding `kind`, and `key`. Do not treat absence as success by itself: before marking a rule fixed, re-read it to confirm the same `metadata.uid` still exists in scope and the intended values are present. A failed or truncated recheck verifies no additional fixes.

Report verified fixes (including individual fields on rules with remaining findings), unresolved findings or questions, fix-at-source items and deployment status, and any failed or unverified updates. If returned, report the recheck's unfiltered `metadata.context.complianceScore` separately; it is not proof that the requested scope was fixed.
