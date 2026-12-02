# terraform-aws-sqs-queue

Terraform module that creates an Amazon SQS queue with an optional dead-letter queue, KMS or SQS-managed encryption, and a queue policy limited to the current account.

Part of the [Raring Group](https://github.com/raringgroup) Terraform module library.

## Usage

```hcl
module "sqs_queue" {
  source = "git::https://github.com/raringgroup/terraform-aws-sqs-queue.git?ref=v0.1.0"

  context = module.context.self

  dlq_enabled           = true
  dlq_max_receive_count = 5
  iam_policy = [{
    policy_id = "Allow-S3-Event-Notifications"
    statements = [{
      sid        = "Allow-S3-Event-Notifications"
      effect     = "Allow"
      actions    = ["SQS:SendMessage"]
      principals = [{ type = "Service", identifiers = ["s3.amazonaws.com"] }]
      conditions = [{ test = "ArnLike", variable = "aws:SourceArn", values = ["arn:aws:s3:::<bucket>"] }]
    }]
  }]
}
```

Naming and tagging come from [`terraform-null-context`](https://github.com/raringgroup/terraform-null-context). Add `_context.tf` to the calling configuration and pass `context = module.context.self`. The context inputs (`enabled`, `namespace`, `environment`, `label_order`, ...) can also be set directly on the module block; they override the passed context.

## Requirements

| Name | Version |
|------|---------|
| terraform | `>= 1.3.0` |
| aws | `>= 4.0` |

## Inputs and outputs

See the variable and output files in this repository for all inputs and outputs.

## Versioning

Releases follow semantic versioning and are tagged `vX.Y.Z`. Pin `?ref=` to a tag.

## Contributing

Work happens on `develop` through feature branches and pull requests. See the Raring Group gitflow standards.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

Derived from the sqs-queue component of [cloudposse/terraform-aws-components](https://github.com/cloudposse/terraform-aws-components/tree/main/modules/sqs-queue), Copyright 2024 Cloud Posse, LLC, under Apache-2.0. `_context.tf` is derived from [cloudposse/terraform-null-label](https://github.com/cloudposse/terraform-null-label), Copyright 2017-2020 Cloud Posse, LLC, under Apache-2.0.
