# Normalized ALM model

Use these shapes when merging ADO + Jira into one brief.

## Requirement

```text
id          : ADO 12345 | Jira PROJ-123
system      : ado | jira
type        : epic | feature | story | bug | other
title       : string
state       : string
priority    : string | null
acceptance  : string[]
parentId    : string | null
childIds    : string[]
labels      : string[]
iteration   : sprint/iteration name | null
release     : version/release name | null
url         : string | null
```

## TestCase

```text
id          : string
system      : ado | jira
title       : string
suitePath   : string[]
steps       : { action, expected }[]
linkedReqIds: string[]
automated   : yes | no | unknown
url         : string | null
```

## Pipeline

```text
id, name, system
triggers[] , stages[] , testJobs[]
artifactNames[]
repo | null
```

## Release

```text
id | name | version
system
environments[] | sequence
approvals[]    # role/group names
linkedReqIds[]
linkedPipeline | null
```

## Coverage row

```text
requirementId → testCaseIds[] → pipelineTestJob? → releaseEnv?
status: covered | partial | untested | orphan-test
```
