---
title: AWS temporary security token has expired
match: 'ExpiredToken.*The security token included in the request is expired'
example: 'An error occurred (ExpiredToken) when calling the GetCallerIdentity operation: The security token included in the request is expired'
links: https://docs.aws.amazon.com/STS/latest/APIReference/API_GetSessionToken.html
---

## Cause
Temporary AWS credentials from AWS IAM Identity Center (SSO), an assumed IAM role,
or STS have passed their expiration time.

## Fix
1. If you use AWS SSO, refresh your session:
   `aws sso login` (or `aws sso login --profile <name>`).
2. If you export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and
   `AWS_SESSION_TOKEN` in your shell, request fresh credentials and verify with
   `aws sts get-caller-identity`.
3. If the token fails immediately after creation, make sure your system clock is
   synced via NTP.
