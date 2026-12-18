# CHANGELOG

## v2.0.0 (2026-12-17)

### Chores

- Merge main into v2 and resolve conflicts
  ([`b91ccf1`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/b91ccf1ccd9668c21316395d8ae77fe1e714fb07))

- Update CI for v1 branch, fix bug in update-documentation.sh
  ([`084eda6`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/084eda64ae577a9c12a2678261377fcbdcbb5b7e))

### Features

- Release v2.0.0
  ([`d3b4e8b`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/d3b4e8b3104518b808aa3efedf747c5f791d212d))

### Breaking Changes

- Merges v2 branch into main with major architectural changes.


## v1.26.0 (2026-12-15)

### Bug Fixes

- Add no_log and harden gitignore
  ([#32](https://github.com/redhat-cop/openshift_virtualization_migration/pull/32),
  [`387ebfd`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/387ebfdb2ba5e7db27ca456699a2f747f4a1ad3b))

- Network map namespace filter
  ([#65](https://github.com/redhat-cop/openshift_virtualization_migration/pull/65),
  [`f2cc9ae`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/f2cc9aec9e35e6d94cb784d2d80d5b07f340f6a3))

- Storage map accumulation and optimize datastore filtering
  ([#49](https://github.com/redhat-cop/openshift_virtualization_migration/pull/49),
  [`7334bfe`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/7334bfeca8f4e5c4a6423cd86f492e36c2ef1f12))

- **ci**: Skip Slack notification for fork PR reviews
  ([#55](https://github.com/redhat-cop/openshift_virtualization_migration/pull/55),
  [`8add5f3`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/8add5f3548e2a8af539897699bc9dba892851d47))

- **ci**: Use pull_request_target for Slack notifications on fork PRs
  ([#53](https://github.com/redhat-cop/openshift_virtualization_migration/pull/53),
  [`2cf83c3`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/2cf83c3c9ecf34701f033568ef58ef9d2706354a))

### Chores

- Add CI support for v2 branch
  ([#69](https://github.com/redhat-cop/openshift_virtualization_migration/pull/69),
  [`368b5cf`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/368b5cf5fc5124c1ea415de02557cd67fe6b67c9))

- Add instributions to install CI tooling in dev environment
  ([#50](https://github.com/redhat-cop/openshift_virtualization_migration/pull/50),
  [`85d5de2`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/85d5de2e368ae533e79b23965a457fa6c2d5bca1))

- Checkout changes from v2
  ([#104](https://github.com/redhat-cop/openshift_virtualization_migration/pull/104),
  [`91b9ae5`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/91b9ae58c8d93957842b4a5f9764f650737aac68))

- Corrected gitleaks false positives
  ([#67](https://github.com/redhat-cop/openshift_virtualization_migration/pull/67),
  [`ae125ea`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/ae125ea0e926a71b2cefda180acd250676c03e85))

- Overrided pinned python version in ansible-lint pre-commit hook
  ([#99](https://github.com/redhat-cop/openshift_virtualization_migration/pull/99),
  [`92e7215`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/92e72157f2095d41a6f24486de0a0a078c27686e))

- Revise workflows and documentation
  ([#79](https://github.com/redhat-cop/openshift_virtualization_migration/pull/79),
  [`7d908e9`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/7d908e91e5f3669c1a8c30f62f7ab6de3d2b2f44))

- Revised Slack notification workflow
  ([#78](https://github.com/redhat-cop/openshift_virtualization_migration/pull/78),
  [`2b83053`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/2b8305371efa13dd7e2c0149ee918df808ec04d2))

- Update documentation, add pre-commit workflow
  ([#48](https://github.com/redhat-cop/openshift_virtualization_migration/pull/48),
  [`4f04432`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/4f044327ffb48ec60dd3dcccfdc77d0c56227930))

- Updated documentation and settings for ansible-lint offline mode
  ([#106](https://github.com/redhat-cop/openshift_virtualization_migration/pull/106),
  [`ae8d372`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/ae8d372deaa61107ac6877fb44ed2c6a585065b9))

### Documentation

- Added ADR template
  ([#73](https://github.com/redhat-cop/openshift_virtualization_migration/pull/73),
  [`522613b`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/522613b2ee8a2d64e9a85edfe03aa0bb12d0413c))

### Features

- Add cleanup playbooks for migration test environments
  ([#51](https://github.com/redhat-cop/openshift_virtualization_migration/pull/51),
  [`c23dd01`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/c23dd01edcdd9c005b95a65d07373ba8402ae802))

- Add ESXi host support for dedicated migration networks
  ([#41](https://github.com/redhat-cop/openshift_virtualization_migration/pull/41),
  [`e22a66d`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/e22a66dedb953530ccada75c27f9c2e02180d8c1))

- Add Gitleaks config and CI workflow
  ([#22](https://github.com/redhat-cop/openshift_virtualization_migration/pull/22),
  [`d22334c`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/d22334c324258b1515211eaaa0d9650c2ff350af))

- Add OVN layer2 topology support to network_mgmt role
  ([#46](https://github.com/redhat-cop/openshift_virtualization_migration/pull/46),
  [`89d432a`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/89d432add757c8242c4a46f3fe91a7dfa006db87))

- Add support for ignored network destination type
  ([#44](https://github.com/redhat-cop/openshift_virtualization_migration/pull/44),
  [`1f7faa5`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/1f7faa5e479f34e230eb579f26b5f13b65d3c4ec))

- Nad ovn layer2 mtu
  ([#85](https://github.com/redhat-cop/openshift_virtualization_migration/pull/85),
  [`c040b3c`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/c040b3c0272d306b2f424485290bf36fec7f3e0b))

- Support multiple portgroups per NAD in network mapping
  ([#102](https://github.com/redhat-cop/openshift_virtualization_migration/pull/102),
  [`f39aa98`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/f39aa98574aecee921658643eff75914d41b5145))

- Support multiple storage map definitions
  ([#42](https://github.com/redhat-cop/openshift_virtualization_migration/pull/42),
  [`5b922da`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/5b922da17ce8301da67e51c9a1a791bc6cef8b62))

- **cluster_healthcheck**: Add cluster health validation role
  ([#39](https://github.com/redhat-cop/openshift_virtualization_migration/pull/39),
  [`98c7842`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/98c78423eb10b6b6e1905a2ad19cd2fc3c6ad1a0))

- **mtv-migrate**: Add warm migration plan support
  ([#18](https://github.com/redhat-cop/openshift_virtualization_migration/pull/18),
  [`40b3bc6`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/40b3bc65d036f965b31c1097ffa8ab51d69ef169))

- **mtv-warm-cutover**: Add warm migration cutover
  ([#19](https://github.com/redhat-cop/openshift_virtualization_migration/pull/19),
  [`b308495`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/b3084953d81255ea7b9cc9792247154a5bb5e954))

- **validate-migration**: Add post-migration checks
  ([#17](https://github.com/redhat-cop/openshift_virtualization_migration/pull/17),
  [`6b91899`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/6b9189968688e10007a62fb77f546d0719e818b5))

### Performance Improvements

- Filter source networks using overrides in network mapping
  ([#40](https://github.com/redhat-cop/openshift_virtualization_migration/pull/40),
  [`f8d40d8`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/f8d40d8b4fc27b4122be817131f0b8a560ed2ca8))


## v1.25.0 (2026-05-06)

### Bug Fixes

- Corrected variable names in validate_migration role (#26) [skip ci]
  ([`d20f0cc`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/d20f0cc694aa184bf01b757a3d9eaffc6ac386d4))

- Corrected web validation component in aap 2.5+ (#33) [skip ci]
  ([`85d39f6`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/85d39f6e9de6ca2c0cfb865b8b4a4534ce20e9fd))

### Chores

- Change to manual release workflow
  ([#36](https://github.com/redhat-cop/openshift_virtualization_migration/pull/36),
  [`c500378`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/c500378c6583f8782ebbe548e74649832d656281))

- **ci**: Restore always() condition for ci job
  ([#36](https://github.com/redhat-cop/openshift_virtualization_migration/pull/36),
  [`c500378`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/c500378c6583f8782ebbe548e74649832d656281))

- **ci**: Update workflow to support manual releases [skip ci]
  ([#36](https://github.com/redhat-cop/openshift_virtualization_migration/pull/36),
  [`c500378`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/c500378c6583f8782ebbe548e74649832d656281))

### Features

- Update default channel to 2.6 (#34) [skip ci]
  ([`3d424d6`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/3d424d657d97fcad820e712f933e007c789385e0))


## v1.24.2 (2026-05-01)

### Bug Fixes

- MFG-463 Update hot_plug compute jinja template
  ([#35](https://github.com/redhat-cop/openshift_virtualization_migration/pull/35),
  [`0a2f8ee`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/0a2f8ee38e1f7da653e7c8b5c7c5846cec910690))


## v1.24.1 (2026-04-15)

### Chores

- Revise min supported Ansible version
  ([#28](https://github.com/redhat-cop/openshift_virtualization_migration/pull/28),
  [`37de237`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/37de23764a7ab74c5850ff2b9acb6524a6e841ab))

### Documentation

- Add table of contents
  ([#30](https://github.com/redhat-cop/openshift_virtualization_migration/pull/30),
  [`f04a1c6`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/f04a1c6ea820bfb84e0ec13727bd660be59dab6d))


## v1.24.0 (2026-04-14)

### Bug Fixes

- Address review feedback on credential management docs
  ([#23](https://github.com/redhat-cop/openshift_virtualization_migration/pull/23),
  [`97d61c1`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/97d61c10aa935fbf6dab341338a88993cb61c5d2))

- Address review feedback on credential practices doc
  ([#24](https://github.com/redhat-cop/openshift_virtualization_migration/pull/24),
  [`02085bf`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/02085bf5a9737ee003e4a8adcbb90b8ff8ad8188))

- Address review feedback on disconnected environment guide
  ([#20](https://github.com/redhat-cop/openshift_virtualization_migration/pull/20),
  [`3679327`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/3679327ee22a42382d0ccb159c5cb478a2f7d975))

- Remove remaining Migration Factory references
  ([#20](https://github.com/redhat-cop/openshift_virtualization_migration/pull/20),
  [`3679327`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/3679327ee22a42382d0ccb159c5cb478a2f7d975))

- **operator-management**: Use empty targetNamespaces for GitOps operator
  ([#21](https://github.com/redhat-cop/openshift_virtualization_migration/pull/21),
  [`efec86a`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/efec86a7b3b3356e7c622ccd92688ab798522adb))

### Documentation

- Add disconnected environment guide
  ([#20](https://github.com/redhat-cop/openshift_virtualization_migration/pull/20),
  [`3679327`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/3679327ee22a42382d0ccb159c5cb478a2f7d975))

- Add disconnected environment guide for Migration Factory
  ([#20](https://github.com/redhat-cop/openshift_virtualization_migration/pull/20),
  [`3679327`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/3679327ee22a42382d0ccb159c5cb478a2f7d975))

- Add secure credential practices guide
  ([#24](https://github.com/redhat-cop/openshift_virtualization_migration/pull/24),
  [`02085bf`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/02085bf5a9737ee003e4a8adcbb90b8ff8ad8188))

### Features

- Add secure credential management with Ansible Vault
  ([#23](https://github.com/redhat-cop/openshift_virtualization_migration/pull/23),
  [`97d61c1`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/97d61c10aa935fbf6dab341338a88993cb61c5d2))

- Add secure credential management with Vault
  ([#23](https://github.com/redhat-cop/openshift_virtualization_migration/pull/23),
  [`97d61c1`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/97d61c10aa935fbf6dab341338a88993cb61c5d2))

- **operator-management**: Add OpenShift GitOps operator
  ([#21](https://github.com/redhat-cop/openshift_virtualization_migration/pull/21),
  [`efec86a`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/efec86a7b3b3356e7c622ccd92688ab798522adb))

- **operator-management**: Add Red Hat OpenShift GitOps operator
  ([#21](https://github.com/redhat-cop/openshift_virtualization_migration/pull/21),
  [`efec86a`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/efec86a7b3b3356e7c622ccd92688ab798522adb))


## v1.23.0 (2026-04-10)

### Features

- Enhance properties for how AAP is subscribed
  ([#14](https://github.com/redhat-cop/openshift_virtualization_migration/pull/14),
  [`6ee3989`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/6ee3989c5d0ed93c2d1cf89edefd11170467dad2))


## v1.22.0 (2026-04-02)

### Bug Fixes

- Allow skipping VMware certificate validation [skip ci]
  ([#11](https://github.com/redhat-cop/openshift_virtualization_migration/pull/11),
  [`e9d7a01`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/e9d7a01ff0c6a2ede32906f6665275b17183569c))

- Correct bugs due to wrong variable names [skip ci]
  ([`dfb3e0b`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/dfb3e0b418dec037dfadd8fcdfc541c6a083c198))

- Correct jinja2 template to omit cacert
  ([#11](https://github.com/redhat-cop/openshift_virtualization_migration/pull/11),
  [`e9d7a01`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/e9d7a01ff0c6a2ede32906f6665275b17183569c))

- MFG-439 Do not retrieve remote VMware provider certificate when insecureSkipVerify=true
  ([#11](https://github.com/redhat-cop/openshift_virtualization_migration/pull/11),
  [`e9d7a01`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/e9d7a01ff0c6a2ede32906f6665275b17183569c))

- Resolve lint errors
  ([`68daa03`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/68daa038eb13efc7b4f0e57556404bc51070206f))

- Resolve markdown lint errors
  ([`95b340e`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/95b340eec640eaffce8f4dee121df72a25df6613))

- Set collection authors
  ([`cd40aec`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/cd40aece64c1df23b0690992d7a9bc6ebf664448))

### Chores

- Add PR template
  ([`ad283fd`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/ad283fd36dbae527fb93dbe3dc0809de0f8bff69))

- Minor typos
  ([`dfb3e0b`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/dfb3e0b418dec037dfadd8fcdfc541c6a083c198))

- Resolve changelogs issues [skip ci]
  ([`c4900b2`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/c4900b2dad0e64007cb17a02186ea823286c22f5))

- Revise build scripts
  ([`75de825`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/75de8257a17c5f31df023ee2891951cd73a06efe))

- Revise configs, pre-commit hooks
  ([`c7e00dd`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/c7e00dd0a9fe28fe9ed04345e3a8d71bd28677b2))

- Update CODEOWNERS (#12) [skip ci]
  ([`41d35c0`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/41d35c010e2b5bbba4ff1eb55176522a5cb0c0a6))

### Documentation

- Add badges to README
  ([`5c5aa00`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/5c5aa00092ca5726a4bb8ceb4f897e727e11e586))

### Features

- Added retry attach subscription
  ([#13](https://github.com/redhat-cop/openshift_virtualization_migration/pull/13),
  [`e6fc0cc`](https://github.com/redhat-cop/openshift_virtualization_migration/commit/e6fc0cc9947c19922b69aebe2a9863fe05610a42))


## v1.21.1 (2025-07-30)

### Bug Fixes

- Corrected issues in network_mgmt role
- Corrected issues in network_mgmt role

## v1.21.0 (2025-07-14)

### Features

- Added ansible.utils dependency
- Added ansible.utils dependency

## v1.20.5 (2025-07-10)

### Bug Fixes

- Corrected variable when creating VDDK secret
- Corrected variable when creating VDDK secret


## v1.20.4 (2025-07-03)

### Bug Fixes

- Corrected aap_utilities enhancements
- Corrected aap_utilities enhancements
- Galaxy dependency management
- Galaxy dependency management

## v1.20.3 (2025-07-01)

### Bug Fixes

- Readme updated with updated dependencies
- Readme updated with updated dependencies

## v1.20.2 (2025-07-01)

### Bug Fixes

- Remove unused collections from requirements-dev and galaxy.yml
- Remove unused collections from requirements-dev and galaxy.yml

## v1.20.1 (2025-06-27)

### Documentation

- Remove day 2 from README
- Remove day 2 from README

## v1.20.0 (2025-06-27)

### Documentation

- Removal of internal docs from collection
- Removal of internal docs from collection

### Features

- Added support for customizing seed content
- Added support for customizing seed content
- Mfg-433 - add deprecation comment to roles and playbooks migrated to openshift_virtualization_ops
  collection
- Mfg-433 - add deprecation comment to roles and playbooks migrated to openshift_virtualization_ops
  collection

## v1.19.1 (2025-06-19)

### Bug Fixes

- Pipeline ci publish job depends on semantic versioning jobs
- Pipeline ci publish job depends on semantic versioning jobs

## v1.19.0 (2025-06-18)

### Bug Fixes

- Added a delay/retries to applying license file
- Added a delay/retries to applying license file
- Mfg-220 include antsibull-changelog into build script
- Mfg-220 include antsibull-changelog into build script
- Remove limitation on usage from README
- Remove limitation on usage from README

### Docs

- Mfg-338: Ansible roles variables for the hub
- Mfg-338: Ansible roles variables for the hub

### Features

- Added MAC Address Role
- Added MAC Address Role

## v1.18.2 (2025-06-07)

### Bug Fixes

- Corrected issues in aap_seed role
- Corrected issues in aap_seed role

### Fix

- Bug fix in aap_seed role task when using AAP token

## v1.18.1 (2025-06-04)

### Bug Fixes

- Migration_factory_aap playbook typo

## v1.18.0 (2025-05-31)

### Features

- Updated AAP manifest logic
- Updated AAP manifest logic

## v1.17.0 (2025-05-29)

### Features

- Added support for storage hot plugging + compute refactoring
- Added support for storage hot plugging + compute refactoring

## v1.16.1 (2025-05-29)

### Bug Fixes

- Corrected logic to verify migration completion
- Corrected logic to verify migration completion

## v1.16.0 (2025-05-20)

### Features

- Adds support for creating nad without depending on the creation of the nncp

## v1.15.2 (2025-05-16)

### Bug Fixes

- Lint lines too long
- Lint lines too long

## v1.15.1 (2025-05-14)

### Bug Fixes

- Updated variables and documentation for vm_backup_restore role
- Updated variables and documentation for vm_backup_restore role

## v1.15.0 (2025-05-14)

### Features

- Updated aap_machine_credentials role to support 2.5
- Updated aap_machine_credentials role to support 2.5

## v1.14.0 (2025-05-14)

### Features

- Mfg-336 - Added validation AAP components are running after install
- Mfg-336 - Added validation AAP components are running after install

## v1.13.1 (2025-05-13)

### Bug Fixes

- Correct invalid variable in vm_lifecycle role
- Correct invalid variable in vm_lifecycle role

## v1.13.0 (2025-05-13)

### Features

- Added validation for vms_per_plan property
- Added validation for vms_per_plan property

## v1.12.5 (2025-05-08)

### Bug Fixes

- Mfg-332 Resolve Collection Syntax Errors for Automation Hub Submission

### Fix

- Mfg-332 Resolve Collection Syntax Errors for Automation Hub Submission
- Mfg-332 Resolve Collection Syntax Errors for Automation Hub Submission
- Mfg-332 Resolve Collection Syntax Errors for Automation Hub Submission

## v1.12.4 (2025-04-30)

### Bug Fixes

- Prep for Ansible 2.19 data tagging testing and add integration testing for rfc1123 filter plugin
- Prep for Ansible 2.19 data tagging testing and add integration testing for rfc1123 filter plugin

### Fix

- Define default values for roles aap_seed, aap_deploy and create_mf_aap_token when not defined by the inventory

## v1.12.3 (2025-04-11)

### Bug Fixes

- Added repository url to galaxy.yml
- Mfg-322 added repository url to galaxy.yml

## v1.12.2 (2025-04-11)

### Bug Fixes

- Add disclaimer to top of readme file for those interested in collection
- Mfg-325 Add disclaimer to top of readme file for those interested in collection

### Documentation

- Fix an unnecessary line

## v1.12.1 (2025-04-10)

### Bug Fixes

- Annotation fix for migration to new collection name
- Annotation fix for migration to new collection name

## v1.12.0 (2025-04-08)

### Features

- Mfg-280 Added support for vm and folder path
- Mfg-280 Added support for vm and folder path

## v1.11.3 (2025-04-08)

### Bug Fixes

- Mfg-282 fix pyvmomi package name
- Mfg-282 fix pyvmomi package name

## v1.11.2 (2025-04-08)

### Bug Fixes

- Mfg-322 remove unreachable links in galaxy.yml
- Remove unreachable links in galaxy.yml

### Docs

- Remove graph generation from docsible

### Documentation

- Remove graph generation from docsible

## v1.11.1 (2025-04-04)

### Bug Fixes

- Ci upload file location
- Role template naming for namespace

## v1.11.0 (2025-04-04)

### Features

- Triggering pipeline
- Triggering pipeline

## v1.10.0 (2025-04-04)

### Features

- Readme text
- Readme text

## v1.9.0 (2025-04-04)

### Features

- Documentation finalization
- Documentation finalization

## v1.8.0 (2025-04-04)

### Features

- Updated collection documentation
- Updated collection documentation

## v1.7.0 (2025-04-04)

### Features

- Mfg-320 migraion_targets role functinality was moved to aap_seed
- Mfg-320 migraion_targets role functinality was moved to aap_seed

## v1.6.9 (2025-04-04)

### Bug Fixes

- Comments in MR template were being rendered unnecessarily
- Mfg-n/a Comments in MR template were being rendered unnecessarily

### Fix

- Setting the default value for the variables controller_validate_certs and aap_validate_certs to
  true

## v1.6.8 (2025-04-04)

### Bug Fixes

- Added changelog, .ansible-lint and requirements file
- Ignore .py files with ansible-lint, enforce mandatory prod linting on pipeline
- Mfg-282 remove galaxy.yml, add changelog, remove ignores from ansible/yaml lint
- Remove galaxy.yml, add changelog, remove ignores from ansible/yaml lint

## v1.6.7 (2025-04-04)

### Bug Fixes

- Switch package name to include namespace
- Switch package name to include namespace

## v1.6.6 (2025-04-04)

### Bug Fixes

- Mfg-282 move the distlib dep into the build script
- Mfg-282 move the distlib dep into the build script

## v1.6.5 (2025-04-04)

### Bug Fixes

- Distlib missing from the semver job to upload artifact
- Distlib missing from the semver job to upload artifact

## v1.6.4 (2025-04-04)

### Bug Fixes

- Fixed the wrong name on the collection upload job
- Mfg-282 fixed the wrong name on the collection upload job

## v1.6.3 (2025-04-04)

### Bug Fixes

- Mfg-282 Linting cleanup for all roles
- Mfg-282 Linting cleanup for all roles

## v1.6.2 (2025-04-03)

### Bug Fixes

- Variable names linting, skipping markdownlint on bootstrap role
- Variable names linting, skipping markdownlint on bootstrap role

## v1.6.1 (2025-04-03)

### Bug Fixes

- Mfg-282 remove version from role readme, clean up fragments, add antsibull lint,...
- Mfg-282 remove version from role readme, clean up fragments, add antsibull lint,...

## v1.6.0 (2025-04-02)

### Bug Fixes

- Add missing python requirements
- Correct playbook lint errors
- Exclude the .ansible folder from linting
- Force installing collections already in the image to validate requirements accuracy
- Force the install of requirements and ignore fqcn warning produced by redhat.openshift.k8s
- Jmespath python dep missing from tox lint configurations
- Linting issues on vm_ssh role
- Lots of minor fixes to pass ansible-test
- Mfg-282 Lots of minor fixes to pass ansible-test
- Requirements check not failing pipeline when requirements aren't listed
- Requirements file variable being overridden in the include and not installing dependencies
- Requirements-dev missing redhat.openshift_virtualization collection

### Features

- Mgf-320 - Remove deprecated roles

## v1.5.0 (2025-04-02)

### Bug Fixes

- Mfg311 - update operator default vars and lightspeed install

### Features

- Mfg-311 - Rename collection to redhat.openshift_virtualization_migration
- Mfg-311 - Rename collection to redhat.openshift_virtualization_migration

## v1.4.0 (2025-04-01)

### Bug Fixes

- Linting issues on vm_ssh role
- Linting issues on vm_ssh role

### Feat

- Mfg-320 - Remove deprecated roles

### Features

- Mgf-320 - Remove deprecated roles

## v1.3.1 (2025-04-01)

### Bug Fixes

- Correct playbook lint errors
- Correct playbook lint errors

### Fix

- Cleanup more files in migration_targets role
- Cleanup operator_management role
- Cleanup validate_migration role
- Cleanup vm_patching role

## v1.3.0 (2025-03-28)

### Features

- Mfg-282 - Resolve variable omissions from hot_plug and lifecycle roles

## v1.2.0 (2025-03-28)

### Features

- Mfg-295 - nmstate role enhancements
- Mfg-295 - nmstate role enhancements

### Fix

- Add missing python packets
- Inventory and .che lint errors
- Mfg-282 fix cleanup of vm_collect

## v1.1.3 (2025-03-24)

### Bug Fixes

- Mfg-282 remove dependencies in mtv_migrate role
- Mfg-282 remove dependencies in mtv_migrate role

## v1.1.2 (2025-03-21)

### Bug Fixes

- Mfg-289 Corrected mtv_management_migration_namespace variable
- Mfg-289 Corrected mtv_management_migration_namespace variable

## v1.1.1 (2025-03-21)

### Bug Fixes

- Mfg-289 Corrected VDDK variables
- Mfg-289 Corrected VDDK variables

## v1.1.0 (2025-03-20)

### Features

- Mfg-289 Added support for VDDK credentials
- Mfg-289 Added support for VDDK credentials

## v1.0.3 (2025-03-20)

### Bug Fixes

- Migration_factory_aap linting issues

### Feat

- Mfg-276 Updates to support AAP 2.5
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content
- Mfg-282 Standardize Ansible Content

## v1.0.2 (2025-03-18)

### Bug Fixes

- Mfg-279 More polish on CI templates and pre-commit configs
- **ci**: Pyproject.toml update to run shell script build
- **ci**: Remove assets from pyproject.toml and add playbooks to build script
- **ci**: Secret scanner using too much memory with other jobs

## v1.0.1 (2025-03-18)

### Bug Fixes

- Add new AH variables for certified and validated
- Add new AH variables for certified and validated
- Added include for doc generation
- Build and publish collection automatically
- Do not import artifacts in docs generation
- Mfg-294 Correct logic to also include empty properties
- Mfg-294 Correct logic to also include empty properties
- Switched from pip to pip3 in pipeline
- Tweaks to galaxy and fresh start readme
- Update the build process to a shell script
- **ci**: Added placeholder "script" section to rules template
- **ci**: Cleaning up comments and adding changelog fragment
- **ci**: Gitlab can't merge script arrays, switching to after_script
- **ci**: Removed the duplicate rules from .gitlab-ci.yml file
- **ci**: Switch to using reference instead of extends
- **ci**: Test merging in the semver template rather than .gitlab-ci.yml
- **Dev Env**: Clean pre-commit configs
- **pipeline**: Gitleaks - Mark project directory as safe for gitleaks scanning
- **pipeline**: Gitleaks - Mark project directory as safe for gitleaks scanning

### Docs

- Mfg-229 Add default request template

### Documentation

- Added collection tags, build ignore and updated repo links
- Changelog fragment covering the merge request template
- Mfg-229 Added default merge request template
- Removed accidental changes to ci process from other task
- Updated template based on MR feedback
- **Dev Env**: Added changelog for local env script

### Feat

- Mfg-282 Added AAP Machine Credentials role

### Features

- Add docsible to pipeline
- Added environment setup script w/ precommit
- Added target and provider namespace to mtv_management role
- Added target and provider namespace to mtv_management role
- Mfg-233 Add env setup script and pre-commit
- **ci**: Add semver with docsible

### Fix

- Add dependencies to requirements.yml and enable entitled content pulls in pipeline
- Add dependencies to requirements.yml and enable entitled content pulls in pipeline
- Allow out of group forks to run the pipeline for improved collaboration
- Allow the pipeline to pull all content and pass min profile
- Allow the pipeline to pull all content and pass min profile
- Ci: update py semver settings
