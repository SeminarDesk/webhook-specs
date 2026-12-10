---
tooling:
  validate: "npm run -s validate"
  lint: "npm run -s lint"

tooling-severity:
  validate: "blocker"
  lint: "important"

risk-paths:
  high:
    - "webhooks.yaml"

axes:
  - name: "payload-compatibility"
    paths: ["webhooks.yaml"]
    description: |
      Receivers parse these payloads; once an event is on `main` it is released. SeminarDesk
      sends, the receiver reads, so the payload rules of a response apply. Breaking for a
      released event: removing or renaming an event name or a payload property; a changed type
      or format; a property that becomes optional or nullable; a removed enum value. Enums are
      closed, so a new enum value breaks receivers that switch on it exhaustively: report it,
      the owner decides. A new event and a new payload property are not breaking. The patch
      shows the lines a change removes or alters: a removed, renamed or retyped payload
      property there is the break to report.
    mode: "actionable"
    severity-bias: "important"
    references:
      - kind: "url"
        path: "https://google.aip.dev/180"
      - kind: "url"
        path: "https://opensource.zalando.com/restful-api-guidelines/#compatibility"

  - name: "house-conventions"
    paths: ["webhooks.yaml"]
    description: |
      A new or changed event follows the events already in this spec; cite the precedent.
      Event naming (`<object>.<action>`), the callback shape, the response the receiver is
      expected to send, payload schema naming. A deviation from the precedent is a finding
      unless the owner's decision is quoted.
    mode: "actionable"
    severity-bias: "important"

  - name: "backend-truth"
    paths: ["webhooks.yaml"]
    description: |
      Every event name and payload claim matches what the backend sends, in
      ../seminardesk-backoffice. Event names are the constants in
      SeminarDeskBase/WebHooks/SemOrgWebHookFilterProvider.vb; the payloads are built by the
      `SendWebhook*` methods of SeminarDeskBase/Global/SemOrgDataProvider.vb. The calls that
      send an event are spread over SemOrg/Controllers/ and SeminarDeskBase/: find them by
      searching `SemOrgWebHookFilterProvider.<Constant>` across both before calling an event
      unsent. A documented event the backend never sends, or a payload property it never
      fills, is a finding. Cite the line that backs a claim.
    mode: "actionable"
    severity-bias: "important"

invariants:
  - id: "next-is-unreleased"
    text: "Work for an unreleased change is committed to `next`. `main` changes only through a release sync from `next`."
  - id: "breaking-needs-decision"
    text: "A breaking change to an event that exists on `main` ships only with the owner's decision quoted in the task or its comments."
---

# Webhook spec: review config

The file under review is a contract, not code. Receivers read the descriptions as promises, so a
description that contradicts the schema, another description or the backend is a defect, not a
style point. Read the whole changed event, not only the changed lines.

Spectral (`npm run lint`) fails on errors only. It reports every callback as an unused component,
because the events are not referenced from `paths`; those warnings are not findings.

`npm run lint` uses the Spectral version pinned in `.tool-versions`, run through mise. Where mise
or the pinned tool is missing, the command fails: report it as a Required Verification
(`mise install` in the repository root), never as a pass.
