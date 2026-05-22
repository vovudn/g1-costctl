# Implementation Notes

## Overview

This project implements a complete AWS cost management CLI tool called `costctl` with 7 commands across 4 resource types (EC2, RDS, S3, EBS volumes).

## Commands Implemented

### Core Commands (Required)

1. **list** - List resources with tag filtering
   - Supports EC2, RDS, S3, EBS volumes
   - Filter by tag presence or absence
   - Pagination for large result sets

2. **cost** - Calculate costs by tag over N days
   - Uses AWS Cost Explorer API
   - Groups by service
   - Shows per-service and total costs

3. **terminate** - Safely delete resources
   - Confirmation prompts (y/N)
   - Force flag for scripting
   - S3 emptiness check
   - Error handling

4. **tag** - Add/update tags on resources
   - Multiple tags in single operation
   - S3 tag merging (preserves existing)
   - RDS ARN lookup

### Stretch Commands (Optional)

5. **clean** - Bulk terminate by tag
   - Dry-run by default
   - Skip terminated resources
   - Only target available volumes

6. **idle** - Find idle EC2 by CPU
   - CloudWatch metrics integration
   - Configurable threshold and time window
   - Excludes keep=true tagged instances

7. **migrate-gp3** - Migrate EBS to gp3
   - Calculate cost savings
   - Live migration (no downtime)
   - Dry-run shows potential savings

## Key Implementation Details

### Error Handling
- Graceful handling of AWS API errors
- User-friendly error messages
- Edge case handling (empty S3 buckets, missing tags)

### Safety Features
- Confirmation prompts for destructive operations
- Dry-run defaults for dangerous commands
- State validation (skip terminated instances, in-use volumes)

### Performance
- Pagination for all list operations
- Efficient API usage
- Bulk operations where supported

## Testing

- Uses `moto` library to mock AWS services
- 25 tests total (10 helpers + 15 commands)
- No real AWS calls during tests

## AWS APIs Used

- EC2: describe_instances, describe_volumes, terminate_instances, delete_volume, create_tags, modify_volume
- RDS: describe_db_instances, list_tags_for_resource, stop_db_instance, add_tags_to_resource
- S3: list_buckets, get_bucket_tagging, put_bucket_tagging, list_objects_v2, delete_bucket
- CloudWatch: get_metric_statistics
- Cost Explorer: get_cost_and_usage

## Files Modified

- `commands/list_cmd.py` - Implemented all 4 resource type handlers
- `commands/cost_cmd.py` - Implemented Cost Explorer integration
- `commands/terminate_cmd.py` - Implemented safe deletion logic
- `commands/tag_cmd.py` - Implemented tagging with merge logic
- `commands/clean_cmd.py` - Implemented bulk cleanup
- `commands/idle_cmd.py` - Implemented CloudWatch metrics analysis
- `commands/migrate_gp3_cmd.py` - Implemented EBS migration

