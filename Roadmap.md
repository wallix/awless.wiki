This page explains the short to long-term roadmap for *awless* and complements [awless Issues](https://github.com/wallix/awless/issues).

We also detail the [[Roadmap Use Cases]] in a separate page.

# Support for more AWS services and more features for services already supported

- Load balancing / Auto-scaling
- CodeDeploy integration
- CloudFormation support
- Simple Queue Service / SNS
- RDS
- DynamoDb
- Lambda
- CloudTrail / CloudWatch

# Queries

The [RDF](https://en.wikipedia.org/wiki/Resource_Description_Framework) model at the core of *awless* enables to perform a lot of queries such as:

- everything inside a VPC
- the siblings of an instance
- [filter queries](https://github.com/wallix/awless/issues/53)

Our current RDF implementation is [badwolf](https://github.com/google/badwolf) which supports a simple [query language](https://github.com/google/badwolf/blob/master/docs/bql.md).

# Templates

awless also includes an easy-to-write template engine (vs. CloudFormation or TerraForm - which we also plan to integrate).

[Templates](https://github.com/wallix/awless/wiki/Templates) are based on a sound-language (which was prototyped in OCaml before being implemented in Go) that we plan to formalize and extend:

- support for selectors (including regular expressions)
- support `for` and `foreach` loops

After the template language matures, we plan to introduce *type checking* for templates, done locally in the awless CLI without performing any query to AWS (even a dry-run).