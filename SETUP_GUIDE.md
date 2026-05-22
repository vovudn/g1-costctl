# Setup Guide - costctl

## Prerequisites

1. **Python 3.11+** installed
2. **AWS Account** with appropriate permissions
3. **AWS CLI** configured with credentials

## Installation Steps

### 1. Install Python Dependencies

```bash
# Install development dependencies (includes pytest, moto)
pip install -r requirements-dev.txt

# Or just runtime dependencies
pip install -r requirements.txt
```

### 2. Configure AWS Credentials

```bash
# Option 1: Using AWS CLI
aws configure

# Option 2: Set environment variables
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

### 3. Verify Installation

```bash
# Check CLI help
python costctl.py --help

# Run tests
python -m pytest tests/ -v

# Expected output: 25 passed
```

## Running Tests

### Run All Tests
```bash
python -m pytest tests/ -v
```

### Run Specific Test Files
```bash
# Test list command
python -m pytest tests/test_list.py -v

# Test terminate command
python -m pytest tests/test_terminate.py -v

# Test clean command
python -m pytest tests/test_clean.py -v

# Test common helpers
python -m pytest tests/test_common.py -v
```

### Run with Coverage
```bash
python -m pytest tests/ --cov=commands --cov-report=html
```

## Usage Examples

### List Resources

```bash
# List all EC2 instances
python costctl.py list ec2

# List EC2 with specific tag
python costctl.py list ec2 --tag Environment=dev

# List EC2 missing a tag
python costctl.py list ec2 --missing-tag Application

# List S3 buckets
python costctl.py list s3

# List EBS volumes
python costctl.py list volume --tag purpose=practice
```

### Cost Analysis

```bash
# Get cost for resources with specific tag (last 7 days)
python costctl.py cost --tag Application=HealthBot --days 7

# Get cost for last 30 days
python costctl.py cost --tag Environment=prod --days 30
```

### Terminate Resources

```bash
# Terminate EC2 instance (with confirmation)
python costctl.py terminate ec2 --id i-0abc123

# Terminate without confirmation
python costctl.py terminate ec2 --id i-0abc123 --force

# Delete S3 bucket (must be empty)
python costctl.py terminate s3 --id my-bucket-name

# Delete EBS volume
python costctl.py terminate volume --id vol-0abc123
```

### Tag Resources

```bash
# Add single tag
python costctl.py tag ec2 --id i-0abc123 --set Owner=alice

# Add multiple tags
python costctl.py tag ec2 --id i-0abc123 --set Owner=alice --set Application=HealthBot

# Tag S3 bucket
python costctl.py tag s3 --id my-bucket --set Environment=dev
```

### Clean (Bulk Terminate)

```bash
# Dry-run (shows what would be deleted)
python costctl.py clean --tag purpose=practice

# Actually delete resources
python costctl.py clean --tag purpose=practice --apply
```

### Find Idle Instances

```bash
# Find instances with <5% CPU over 24 hours
python costctl.py idle --threshold 5 --hours 24

# Custom threshold and time window
python costctl.py idle --threshold 10 --hours 48
```

### Migrate EBS to gp3

```bash
# Dry-run (show potential savings)
python costctl.py migrate-gp3

# Migrate specific volume
python costctl.py migrate-gp3 --apply --volume-id vol-0abc123

# Migrate ALL gp2 volumes
python costctl.py migrate-gp3 --apply
```

## Troubleshooting

### Python Not Found

**Windows:**
- Install Python from python.org or Microsoft Store
- Make sure to check "Add Python to PATH" during installation

**Linux/Mac:**
```bash
# Install Python 3.11+
sudo apt install python3.11  # Ubuntu/Debian
brew install python@3.11     # macOS
```

### AWS Credentials Error

```
botocore.exceptions.NoCredentialsError: Unable to locate credentials
```

**Solution:**
```bash
# Configure AWS CLI
aws configure

# Or set environment variables
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
```

### Permission Denied Errors

```
An error occurred (UnauthorizedOperation) when calling the DescribeInstances operation
```

**Solution:** Ensure your IAM user/role has these permissions:
- EC2: `ec2:Describe*`, `ec2:TerminateInstances`, `ec2:CreateTags`, `ec2:DeleteVolume`
- RDS: `rds:Describe*`, `rds:StopDBInstance`, `rds:AddTagsToResource`
- S3: `s3:ListAllMyBuckets`, `s3:GetBucketTagging`, `s3:PutBucketTagging`, `s3:DeleteBucket`
- CloudWatch: `cloudwatch:GetMetricStatistics`
- Cost Explorer: `ce:GetCostAndUsage`

### Tests Failing

```bash
# Make sure moto is installed
pip install moto pytest pytest-cov

# Run tests with verbose output
python -m pytest tests/ -v -s
```

## AWS Permissions Required

### Read-Only Operations (list, cost, idle)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeVolumes",
        "rds:DescribeDBInstances",
        "rds:ListTagsForResource",
        "s3:ListAllMyBuckets",
        "s3:GetBucketTagging",
        "cloudwatch:GetMetricStatistics",
        "ce:GetCostAndUsage"
      ],
      "Resource": "*"
    }
  ]
}
```

### Write Operations (terminate, tag, clean, migrate-gp3)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:TerminateInstances",
        "ec2:CreateTags",
        "ec2:DeleteVolume",
        "ec2:ModifyVolume",
        "rds:StopDBInstance",
        "rds:AddTagsToResource",
        "s3:DeleteBucket",
        "s3:PutBucketTagging"
      ],
      "Resource": "*"
    }
  ]
}
```

## Next Steps

1. Run `python -m pytest tests/ -v` to verify all 25 tests pass
2. Try commands against your AWS account
3. Review REFLECTIONS.md for implementation insights
4. Customize for your team's needs

## Support

For issues or questions:
1. Check the module docstrings in `commands/*_cmd.py`
2. Review test cases in `tests/test_*.py`
3. Read the AWS boto3 documentation
