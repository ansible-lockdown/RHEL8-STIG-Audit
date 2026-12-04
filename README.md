# RHEL/CentOS 8 Syver config

## Overview

Audit based on STIG v2.8.0 01 Jul 2026

Ability to audit a system using a lightweight binary to check the current state.

This is:

- very small < 14MB
- lightweight
- self-contained

It works using a set of configuration files and directories to audit STIG of RHEL/CentOS 8 servers. These files/directories correlate to the STIG Level and STIG_ID

Tested on

- RHEL8
- CentOS8
- Rocky8
- Alma-Linux 8

Feedback on any differences between OSs please raise an issue

## Requirements

You must have [syver](https://github.com/krameff/syver) >= 0.16.0 available to your host you would like to test. The audit content uses the goss file format, which syver reads unchanged.
Syver replaces goss as it is a signed fork that is regularly updated.

You must have sudo/root access to the system as some commands require privilege information.

Assuming you have already cloned this repository you can run syver from where you wish.

Please refer to the audit documentation for usage.

- [readthedocs](https://ansible-lockdown.readthedocs.io/en/latest/)

This also works alongside the [Ansible Lockdown RHEL8-STIG role](https://github.com/ansible-lockdown/RHEL8-STIG)

Which will:

- install
- audit
- remediate
- audit

## Join us

On our [Discord Server](https://www.lockdownenterprise.com/discord) to ask questions, discuss features, or just chat with other Ansible-Lockdown users

Set of configuration files and directories to run the first stages of STIG RHEL8 based servers

This is configured in a directory structure level.

Syver is run based on the goss.yml file in the top level directory. This specifies the configuration.

## Further information

- [syver documentation](https://github.com/krameff/syver/blob/main/docs/index.md)
- [goss vs syver](https://github.com/krameff/syver/blob/main/docs/goss-vs-syver.md)
- [STIG standards](https://public.cyber.mil/stigs/)
