# log-rotator-bash
A production-ready Bash script designed to automate the process of copying and organizing log files based on deployment modes.
Features
- Environment Validation: Strict check for `$DEPLOY_MODE` variable (DEV/PROD).
- Dynamic Directory Management:Automatically creates target backup paths if they don't exist.
- Detailed Logging:Each file operation is timestamped for audit purposes.
- **Safety Checks:** Verifies source paths before execution.

Usage
1. Set the deployment mode:
   export DEPLOY_MODE="DEV" or "PROD"
2. Run the script with the source directory as an argument:
     ./backup-script.sh /path/to/logs
