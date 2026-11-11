---
name: messier-save-log-athena
description: Query the Messier save listing log (flight recorder) in Athena, to see why a save merged the way it did. Use when you need MERGE_LOG, SAVE_LISTING_START or SAVE_LISTING_COMPLETE events for a listing or property.
license: MIT
compatibility: opencode
metadata:
  workflow: debug,investigate
  audience: developers
---

# Messier save listing log in Athena

Read the runbook first: [Messier - Debug a Save with the Flight Recorder (Save Listing Log)](https://compass-tech.atlassian.net/wiki/spaces/snlrunbooks/pages/7130873933/Messier+-+Debug+a+Save+with+the+Flight+Recorder+Save+Listing+Log). It has the event types, which `listing_id` each event uses, the table names, partition registration, scan costs, sample queries and how to read a merge log. This skill only adds how to run it from the command line.

## Rules

- Athena bills by data scanned. Filter on `year`, `month`, `day`, `hour` and `listing_id`, and add `limit`.
- Read-only. Ask the user before any DDL: `ALTER TABLE ... ADD PARTITION`, `MSCK REPAIR TABLE`, `CREATE`, `DROP`.

## Connect

Access is the `AWSReservedSSO_ListingServices` role. Check it without printing the email:

```bash
aws sts get-caller-identity --query Arn --output text | sed -E 's#/[^/]+@[^/]+$#/<email>#'
```

Region is `us-east-1`. Use workgroup `production`.

Get a `ucAddressSha` or `externalListingSha` from the database with the `messier-psql` skill. The runbook's "Which listing_id to use" table says which one each event needs.

## Run a query

```bash
Q="select event_type, event_timestamp, json_data
   from production.save_listing_log_partitioned
   where year='2026' and month='11' and day in ('05','06')
     and event_type = 'MERGE_LOG' and listing_id = '<ucAddressSha>'
   order by event_timestamp desc limit 5"
ID=$(aws athena start-query-execution --region us-east-1 --work-group production \
  --query-string "$Q" --query QueryExecutionId --output text)
until S=$(aws athena get-query-execution --region us-east-1 --query-execution-id $ID \
  --query 'QueryExecution.Status.State' --output text); [ "$S" != RUNNING ] && [ "$S" != QUEUED ]; do sleep 3; done
echo "state=$S"
aws athena get-query-execution --region us-east-1 --query-execution-id $ID \
  --query 'QueryExecution.[Status.StateChangeReason,Statistics.DataScannedInBytes]' --output text
aws athena get-query-results --region us-east-1 --query-execution-id $ID --output json
```

## Check that a day is registered

Partitions are not registered automatically. Before you query a day, check both sides (both read-only):

```bash
aws s3 ls s3://compass-production-listing-services-save-listing-log/log/year=2026/month=11/
aws glue get-partitions --region us-east-1 --database-name production \
  --table-name save_listing_log_partitioned \
  --expression "year='2026' and month='11' and day='06'" --query 'length(Partitions)'
```

If S3 has the day and Glue returns 0, ask the user, then register the hours with the runbook's `ALTER TABLE ... ADD IF NOT EXISTS PARTITION`. One `ALTER TABLE` can take many `PARTITION` clauses, so one statement can load a whole day. Run it through `start-query-execution` like a query.

## When it fails

- **`AccessDenied` on Athena, Glue or the bucket**: wrong role, or access has expired. Tell the user.
- **No rows and 0 bytes scanned**: the partition is not registered. See "Check that a day is registered".
- **An event is missing**: the runbook's Optimizely `event_types_to_skip` may drop it. Don't change it without the user's approval.
