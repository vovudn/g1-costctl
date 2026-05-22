# Quick Start Guide

## Get Started in 5 Minutes

### 1. Install Dependencies

```bash
# Install Python packages
pip install -r requirements-dev.txt
```

### 2. Run Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Expected output: 25 passed
```

### 3. Try the CLI

```bash
# Show help
python costctl.py --help

# List all commands
python costctl.py list --help
python costctl.py cost --help
python costctl.py terminate --help
```

### 4. Configure AWS (for real usage)

```bash
# Option 1: AWS CLI
aws configure

# Option 2: Environment variables
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
export AWS_DEFAULT_REGION=us-east-1
```

### 5. Run Against Your AWS Account

```bash
# List all EC2 instances
python costctl.py list ec2

# List with tag filter
python costctl.py list ec2 --tag Environment=dev

# Get cost for last 7 days
python costctl.py cost --tag Application=MyApp --days 7

# Find idle instances
python costctl.py idle --threshold 5 --hours 24
```

## Command Cheat Sheet

### List Resources
```bash
python costctl.py list ec2                          # All EC2 instances
python costctl.py list ec2 --tag Env=dev            # Filter by tag
python costctl.py list ec2 --missing-tag Owner      # Missing tag
python costctl.py list s3                           # All S3 buckets
python costctl.py list volume                       # All EBS volumes
```

### Cost Analysis
```bash
python costctl.py cost --tag App=MyApp --days 7     # Last 7 days
python costctl.py cost --tag Env=prod --days 30     # Last 30 days
```

### Terminate Resources
```bash
python costctl.py terminate ec2 --id i-abc123       # With confirmation
python costctl.py terminate ec2 --id i-abc123 --force  # No confirmation
python costctl.py terminate s3 --id my-bucket       # Delete bucket
python costctl.py terminate volume --id vol-abc123  # Delete volume
```

### Tag Resources
```bash
python costctl.py tag ec2 --id i-abc123 --set Owner=alice
python costctl.py tag ec2 --id i-abc123 --set Owner=alice --set App=MyApp
```

### Bulk Operations
```bash
python costctl.py clean --tag purpose=test          # Dry-run
python costctl.py clean --tag purpose=test --apply  # Actually delete
```

### Find Idle Instances
```bash
python costctl.py idle                              # Default: 5% CPU, 24h
python costctl.py idle --threshold 10 --hours 48    # Custom threshold
```

### Migrate to gp3
```bash
python costctl.py migrate-gp3                       # Show savings
python costctl.py migrate-gp3 --apply --volume-id vol-abc  # Migrate one
python costctl.py migrate-gp3 --apply               # Migrate all
```

## Testing

### Run All Tests
```bash
python -m pytest tests/ -v
```

### Run Specific Tests
```bash
python -m pytest tests/test_list.py -v             # List command
python -m pytest tests/test_terminate.py -v        # Terminate command
python -m pytest tests/test_clean.py -v            # Clean command
python -m pytest tests/test_common.py -v           # Helper functions
```

### Run with Coverage
```bash
python -m pytest tests/ --cov=commands --cov-report=html
# Open htmlcov/index.html in browser
```

## Documentation

- **SETUP_GUIDE.md** - Detailed setup and troubleshooting
- **IMPLEMENTATION_SUMMARY.md** - Technical details
- **REFLECTIONS.md** - Implementation insights
- **SUBMISSION_CHECKLIST.md** - Submission steps
- **COMPLETION_REPORT.md** - Project summary

## Safety Tips

1. **Test with test resources first** - Tag them with `purpose=test`
2. **Use dry-run** - Commands like `clean` default to dry-run
3. **Confirm before delete** - Terminate asks for confirmation
4. **Check S3 buckets** - Must be empty before deletion
5. **Backup important data** - Always have backups

## Troubleshooting

### Python not found
```bash
# Windows: Install from python.org or Microsoft Store
# Linux: sudo apt install python3.11
# Mac: brew install python@3.11
```

### AWS credentials error
```bash
aws configure
# Or set environment variables
```

### Tests failing
```bash
pip install -r requirements-dev.txt
python -m pytest tests/ -v -s
```

### Permission denied
Check IAM permissions - see SETUP_GUIDE.md for required permissions

## Next Steps

1. Run tests: `python -m pytest tests/ -v`
2. Try commands against your AWS account
3. Read REFLECTIONS.md for insights
4. Check SUBMISSION_CHECKLIST.md for submission steps

## Pro Tips

1. **Combine commands:**
   ```bash
   # Find and terminate idle instance
   IDLE_ID=$(python costctl.py list ec2 --tag Env=dev | awk 'NR==4{print $1}')
   python costctl.py terminate ec2 --id $IDLE_ID
   ```

2. **Export to file:**
   ```bash
   python costctl.py list ec2 > inventory.txt
   python costctl.py cost --tag App=MyApp --days 30 > cost_report.txt
   ```

3. **Use with cron:**
   ```bash
   # Daily idle check
   0 9 * * * /path/to/costctl.py idle --threshold 5 | mail -s "Idle Instances" admin@example.com
   ```

## Support

- Check module docstrings: `commands/*_cmd.py`
- Review test cases: `tests/test_*.py`
- Read AWS boto3 docs: https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

---

**Ready to go!**

Start with: `python -m pytest tests/ -v`
