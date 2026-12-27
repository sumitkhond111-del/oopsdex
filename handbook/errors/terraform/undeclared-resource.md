---
title: Terraform cannot find the referenced resource
match: 'Reference to undeclared resource'
example: 'Error: Reference to undeclared resource'
links: https://developer.hashicorp.com/terraform/language/expressions/references
---

## Cause
An expression refers to a resource address like `aws_s3_bucket.logs` that has no
matching `resource` block in the current module. Common causes are a typo in the
resource type or name, a deleted block, or a resource defined in another module.

## Fix
1. Check the spelling of both the resource type and local name against the `resource`
   block.
2. If the resource is a `data` source, prefix the reference with `data.`, such as
   `data.aws_ami.ubuntu.id`.
3. If the resource lives in another module, expose it with an `output` block in that
   module and read `module.<name>.<output>`.
4. If you removed the resource intentionally, remove or update the remaining
   references to it, then run `terraform validate`.
