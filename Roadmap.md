This page explains the short to long-term roadmap for *awless* and complements [awless Issues](https://github.com/wallix/awless/issues).

# Features

1. **Meta templates** are compact and concise template that reuse all existing basic templates. This allows user to deploy complex infrastructure using a concise yet complete template.

2. Users should be able to nuke/destroy resources tree (_--cascade-delete_) while having sound prompting/review/confirm. For example: remove this subnet and all dandling resources; delete a VPC easily

3. List entities in all local regions (new region column added dynamically) _--all-local-regions_

4. Show entities across all local synced regions _--all-local-regions_

5. Being able to resume a `awless run` or `awless revert` _--continue_

6. In templates, being able to reference some AWLESS builtin and ENV data (injected during compilation). For example: .... AWLESS.MY_IP

7. Revert multiple IDs

8. In template user can reference properties of created resources (bug feature requiring lots of sound work).

9. User can show a reference from the past with the `--history` flag (urrently in awless, local graph & data are under git already!)

10. Fix the awless-scheduler with latest awless and make it so that we can install locally as a systemd  or launchctl service.


# More AWS services

- CodeDeploy integration
- CloudFormation support
- DynamoDb
- CloudTrail / CloudWatch

# Queries

The [RDF](https://en.wikipedia.org/wiki/Resource_Description_Framework) model at the core of *awless* enables to perform a lot of queries such as:

- everything inside a VPC
- the siblings of an instance
- [filter queries](https://github.com/wallix/awless/issues/53)

Our current RDF implementation is [badwolf](https://github.com/google/badwolf) which supports a simple [query language](https://github.com/google/badwolf/blob/master/docs/bql.md).

# Templates

awless also includes an easy-to-write template engine (vs. CloudFormation or TerraForm).

[Templates](https://github.com/wallix/awless/wiki/Templates) are based on a sound-language (which was prototyped in OCaml before being implemented in Go) that we plan to formalize and extend:

- support for selectors (including regular expressions)
- support `for` and `foreach` loops

After the template language matures, we plan to introduce *type checking* for templates, done locally in the awless CLI without performing any query to AWS (even a dry-run).