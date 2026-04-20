# aws-sdk-go-v2-curated — Workspace Overlay

This repository is a **fork of `aws/aws-sdk-go-v2`** maintained by 0ics-srls, with two additional files at the root that turn the 466-module Smithy monorepo into a single-indexation Go workspace for [xmp4](https://mcp.example4.ai) semantic indexing.

**Source**: pinned to upstream tag `v1.41.5`.
**Branch**: `curated/v1.41.5` (this branch).

## What we add

| File | Purpose |
|---|---|
| `go.work` | Synthetic Go workspace with `use (...)` directive listing only the curated modules (50 popular AWS services + 33 core/internal). Generated from `curated-modules.txt` via `go work init && xargs go work use`. |
| `curated-modules.txt` | Source-of-truth list of which AWS service/* and internal/* modules are included. Update this file then regenerate `go.work` to add new services. |

## Why curated (not all 466)

`aws/aws-sdk-go-v2` ships **466 independent `go.mod` modules** — one per AWS service (Smithy codegen pattern). Running our scanner over upstream produces 466 separate indexations, each a separate ProcMon execution = ~8-12 hours of cluster work + 466 SCIP files + 466 PublishedProject entries with broken cross-references.

With a synthetic `go.work` listing only the modules we actually want indexed (50 top services + 33 core/internal), `scip-go` (with workspace-mode fix from upstream commit 9b17924+) produces **1 SCIP file** covering all included modules.

**Validated locally**:
- 1 indexation
- ~2 minutes runtime
- 686 MB SCIP / 728 MB published index
- 1.36M symbols
- 9388 documents
- 6953 published source files

vs upstream raw mode: 466 × runs, much heavier total cost.

## Curated services (v1)

50 services chosen by AI-coding demand priority:

```
s3 ec2 dynamodb lambda iam sqs sns secretsmanager cloudwatch kms
cloudfront route53 apigateway apigatewayv2 eventbridge ses ssm sfn glue kinesis
firehose ecs eks ecr elasticache opensearch elasticloadbalancingv2 autoscaling cloudformation sts
organizations acm wafv2 xray athena redshift rds neptune memorydb docdb
bedrock bedrockagent bedrockruntime sagemaker comprehend translate textract rekognition transcribe efs
```

Plus all `internal/*` and `service/internal/*` modules (transitive deps), plus root `aws/protocol/eventstream`, `config`, `credentials`.

## Adding a new service

1. Edit `curated-modules.txt` (append `service/<new-name>`)
2. Regenerate `go.work`: `go work init && xargs go work use < curated-modules.txt`
3. Commit + push
4. Re-trigger indexing in xmp4 dashboard

## Indexer requirement

scip-indexer-go **v2.2.0+** (with workspace mode support; pins scip-go upstream commit 9b17924).

## Rebase to new upstream version

When `aws/aws-sdk-go-v2` releases a new major version:

1. Fetch upstream: `git fetch upstream`
2. Reset main to new tag: `git checkout main && git reset --hard <new-tag>`
3. Force push main (no curated overlay on main)
4. Create new curated branch: `git checkout -b curated/<new-tag>`
5. Re-generate `go.work` (some modules may have been added/renamed in upstream)
6. Verify `curated-modules.txt` services still exist
7. Commit + push curated branch

---

**Maintained by**: 0ics srl, Bologna, Italy
**xmp4 server source**: private at `0ics-srls/lsai-xmp4`
**xmp4 public docs**: https://github.com/0ics-srls/lsai-xmp4.public
**Live endpoint**: https://mcp.example4.ai
