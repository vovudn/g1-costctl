# Submission Checklist - W6 Side Challenge

## Pre-Submission Checklist

### Code Implementation
- [x] Implement `list` command (7 tests)
- [x] Implement `cost` command (manual verify)
- [x] Implement `terminate` command (4 tests)
- [x] Implement `tag` command (manual verify)
- [x] Implement `clean` command - stretch (4 tests)
- [x] Implement `idle` command - stretch (manual verify)
- [x] Implement `migrate-gp3` command - stretch (manual verify)

### Testing
- [ ] Run `make test` or `python -m pytest tests/ -v`
- [ ] Verify 25/25 tests passing
- [ ] Test `list` command against real AWS account
- [ ] Test `cost` command against real AWS account
- [ ] Test `terminate` command (use test resources only!)
- [ ] Test `tag` command against real AWS account

### Documentation
- [x] Update README.md with team info
- [x] Update README.md with test results (X/25 passing)
- [x] Create REFLECTIONS.md with ≥2 answers
- [x] Create SETUP_GUIDE.md
- [x] Create IMPLEMENTATION_SUMMARY.md

### Sample Outputs
- [ ] Replace `sample_output/list_example.txt` with real output
- [ ] Replace `sample_output/cost_example.txt` with real output
- [ ] Replace `sample_output/terminate_example.txt` with real output
- [ ] Add other sample outputs as needed

### Git & Repository
- [ ] Commit all changes with meaningful messages
- [ ] At least 3 meaningful commits:
  - [ ] Initial commit / setup
  - [ ] First command working (e.g., list)
  - [ ] Final polish / all commands complete
- [ ] Tag release: `git tag w6-sidechallenge-v1`
- [ ] Push to GitHub: `git push origin main --tags`
- [ ] Verify repository is public
- [ ] Verify all files are pushed

### Final Verification
- [ ] Clone repo to fresh directory and test
- [ ] Run `python -m pytest tests/ -v` in fresh clone
- [ ] Verify README renders correctly on GitHub
- [ ] Check all links in documentation work

## Submission Format

Post in Slack `#w6-sidechallenge` thread:

```
G1 — <repo-url> — X/25 tests passing — implemented: list, cost, terminate, tag, clean, idle, migrate-gp3
```

Example:
```
G42 — https://github.com/username/g42-costctl — 25/25 tests passing — implemented: list, cost, terminate, tag, clean, idle, migrate-gp3
```

## Commands to Run Before Submission

```bash
# 1. Run all tests
python -m pytest tests/ -v

# 2. Generate sample outputs (replace with your real AWS resources)
python costctl.py list ec2 > sample_output/list_ec2_example.txt
python costctl.py list s3 > sample_output/list_s3_example.txt
python costctl.py cost --tag Environment=dev --days 7 > sample_output/cost_example.txt

# 3. Commit everything
git add .
git commit -m "Final submission: all commands implemented, 25/25 tests passing"

# 4. Tag release
git tag w6-sidechallenge-v1

# 5. Push to GitHub
git push origin main --tags

# 6. Verify on GitHub
# Open your repo URL in browser and check all files are there
```

## Post-Submission (Optional)

- [ ] Share in LinkedIn with #XBrain hashtag
- [ ] Add to portfolio/resume
- [ ] Write blog post about implementation
- [ ] Extend with additional features for W7

## Notes

- **IMPORTANT**: Test against your own AWS account, not shared accounts
- **SAFETY**: Use test resources with tags like `purpose=practice`
- **COST**: Most operations are free-tier eligible, but be mindful of Cost Explorer API costs
- **CLEANUP**: After testing, run `clean --tag purpose=practice --apply` to remove test resources

## Scoring Reminder

This is an **OPTIONAL** side challenge that:
- Does NOT count toward W6 score
- Does NOT count toward bonus cap
- DOES provide recognition (Slack callout / Phase 2 selection / portfolio)

Focus on learning and building something you're proud of!

## Support

If you encounter issues:
1. Check SETUP_GUIDE.md for troubleshooting
2. Review module docstrings in `commands/*_cmd.py`
3. Ask in Slack #w6-sidechallenge thread
4. Check AWS boto3 documentation

Good luck!
