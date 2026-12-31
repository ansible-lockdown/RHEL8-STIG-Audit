# Changelog

## STIG V2R9 - 2026 October - V2R8 -> V2R9 benchmark alignment

Aligned to DISA RHEL 8 STIG Version 2, Release 9 (30 September 2026). Three rules added, one
removed, 371 controls in total, and no severity changed, so nothing moved between `cat_`
directories.

- **RHEL-08-010293 is new and had no test.** The benchmark now requires `/etc/pki/tls/openssl.cnf`
  to carry `.include = /etc/crypto-policies/back-ends/opensslcnf.config`, which is what makes the
  systemwide crypto policy reach OpenSSL at all. Without it, every other crypto-policy control can
  pass while OpenSSL quietly ignores the policy
- **RHEL-08-010287 is new and had no test**, asserting that `CRYPTO_POLICY` stays commented out in
  `/etc/sysconfig/sshd` so sshd inherits the systemwide policy rather than overriding it
- **RHEL-08-030565 is new and had no test.** Added the paired config and running checks for the
  `privileged-useradd` audit rule, following the shape already used for the neighbouring
  privileged-command controls
- **RHEL-08-010471 was withdrawn as deprecated.** Its test file and toggle are removed
- **RHEL-08-010020 accepted a subpolicy the benchmark no longer allows.** The test matched
  `/^FIPS/`, which passes for `FIPS:STIG` and any other suffix. V2R9 deleted the note permitting
  `FIPS:<SUBPOLICY>`, so the match is now anchored to `FIPS` exactly
- **RHEL-08-020200 and RHEL-08-020210 still enforced the 60-day maximum password lifetime.** The
  benchmark raised it to 180 days, so both tests reported a finding against a host configured
  exactly as V2R9 requires. Their bounds are rewritten, and the existing-password test now also
  treats a zero or negative value as the finding the benchmark says it is
- **RHEL-08-020101 asserted `requisite` where the benchmark now specifies `required`** for
  `pam_pwquality.so`
- **79 identifier values and 28 titles were behind the benchmark.** Every `Rule_ID` and `Vul_ID` in
  the tree is now set from the V2R9 XCCDF rather than patched by delta, so a value that had drifted
  by more than one release is corrected too. 1002 identifier occurrences were checked afterwards
  and all match
- benchmark version string moved to `v2.9.0` in the three places that define or state it:
  `vars/STIG.yml`, `run_audit.sh` (`BENCHMARK_VER`) and `README.md`. The paired remediation role
  resolves this branch through `audit_git_version`, so the two must move together
- **`run_audit.sh` reported no hostname on a host without the `hostname` command.** It read the
  name with `hostname`, which minimal images such as UBI do not ship, so the run printed
  `hostname: command not found` and `host_hostname` in the Benchmark MetaData block was `null`. It
  now reads `uname -n`, which coreutils provides on every host and returns the same name
- **`run_audit.sh` now runs [syver](https://github.com/krameff/syver) v0.16.0 or later, replacing
  goss.** Syver is the signed continuation of the krameff goss fork and reads this content
  unchanged. `AUDIT_BIN` defaults to `/usr/local/bin/syver` and `AUDIT_BIN_MIN_VER` moves from
  `0.4.8` to `0.16.0`, so a goss binary now fails the version pre-check. The paired remediation role
  installs syver v0.16.0 and must carry that change before this one is used. A full run gives the
  same result for every test under syver 0.16.0 as under goss v0.5.0. The README requirements and
  links describe syver
- **RHEL-08-010120, RHEL-08-020180 and RHEL-08-020210 matched account names as substrings.** Each
  looked up an interactive user with `grep $user /etc/shadow`, which also matches longer names, so a
  compliant user `ad` failed on the system account `adm`. Each now compares the name exactly with
  `awk`. RHEL-08-010120 also skips `!` and `*` hashes, which the check text does not evaluate, and
  RHEL-08-010120 and RHEL-08-020210 now pass a host with no interactive accounts instead of failing
  it. RHEL-08-020210 fails an account with no maximum set, as the check text's `$5 <= 0` does
- **RHEL-08-020090 failed the check text's own example.** Its patterns used unescaped `[` `]`, which
  matched any line starting with one of the letters inside, required site values such as
  `id_provider = ldap`, and its `matchrule` pattern had no closing `/`, so it was compared as literal
  text and never matched. It now requires a `[certmap/<domain>/<rule>]` section with `matchrule`,
  `maprule` and `domains` lines, as the check text's finding condition does
- **RHEL-08-020018, RHEL-08-020020 and RHEL-08-020022 could not pass.** Their `authfail` pattern
  had no closing `/`, the `exec` (`grep -i dir`) dropped the `account required pam_faillock.so` line
  the test then required, and single spaces in the patterns missed the aligned columns PAM files
  use. The `exec` is now the check text's `grep pam_faillock.so`, and the patterns accept any
  whitespace between fields. These apply only to RHEL 8.0 and 8.1
- **RHEL-08-020015, RHEL-08-030320 and the running-value test of RHEL-08-040210 never ran.** Each
  file had a YAML structure fault that the audit binary skipped without a message: 020015 had no
  `file:` resource key, 030320 spelled it `commmand`, and 040210 left the sysctl name outside
  `kernel-param:`. Each test is now read and run. 030320 also grepped for `ssk-keysign`, now the check
  text's `ssh-keysign`. 020015 matched `unlock_time = ^[1-9]`, which no line can contain; it now
  requires an active `unlock_time = 0` and fails any non-zero value, and accepts any spacing around
  `=`. A full run adds 7 tests
- **RHEL-08-010384 accepted a sudo `timestamp_timeout` from 1 to 10.** The check text now
  requires exactly `0` and calls any other value, including a negative one, a finding. The test
  now passes only `timestamp_timeout=0` in a `Defaults` line of `/etc/sudoers` or `/etc/sudoers.d`,
  and fails a positive or negative value, a commented line or a missing one
- **RHEL-08-030610 could not fail a host with a world-readable custom rules file.** One test
  compared multi-line `stat` output with `le: 600`, which the audit binary rejects as a stdout
  matcher, so it errored on every host. The other passed when any one file in
  `/etc/audit/rules.d/` was `600` or `400`, so a `custom.rules` at `0644` passed. Neither looked at
  `/etc/audit/audit.rules`, which V2R9 now names, or `auditd.conf`. Two tests now list every
  `*.rules` file in `rules.d`, and `audit.rules` with `auditd.conf`, whose mode is more permissive
  than `0600`, and pass only when the list is empty
- **RHEL-08-010423 could never pass.** Its running-value test grepped for `slub_debug` and then
  required `init_on_free=1` both to appear and not to appear. Its configuration test matched
  `GRUB_CMDLINE_LINUX*`, and needed whitespace after `init_on_free=1`, so the value at the end of
  the quoted line failed. The configuration test now reads the check text's `GRUB_CMDLINE_LINUX`
  line and accepts the argument in any position. The running-value test reads `kernelopts` in the
  GRUB environment block, which is what `grubby --update-kernel=ALL` from the fix text changes. Its
  first block also gains the CCI it was missing
- **RHEL-08-010141 did not check the superuser name it is about.** V2R9 makes a `superusers` name
  equal to a standard administrative account (`root`, `admin`, `administrator`, `superuser`,
  `unlock`) a finding, in any case. The `01_users` test now fails those names, and a new test reads
  `superusers` from `grub.cfg` in the bootloader directory and fails it when missing or one of
  those names. On UEFI hosts that directory stays `/boot/efi/EFI/<distribution>`, which is where
  RHEL 8.10's `grub2-setpassword` writes `user.cfg` and where GRUB reads it, although the V2R9 text
  calls it the legacy location
- **RHEL-08-020010, RHEL-08-020012, RHEL-08-020014 and RHEL-08-020016 shared the faults fixed in
  RHEL-08-020018 to RHEL-08-020022.** Three ran `grep -i dir`, which drops the
  `account required pam_faillock.so` line they then required, and all four used single spaces
  where PAM files align columns. RHEL-08-020012 matched `fail_interval=(^[1-8]...)`, which no line
  can contain, and RHEL-08-020016's `system-auth` test checked `unlock_time` instead of `dir`. Each
  now runs `grep pam_faillock.so` and accepts any whitespace. `deny` must be 1 to 3,
  `fail_interval` 1 to 900, `unlock_time=0` on both the `preauth` and `authfail` lines for 020014,
  and 020016 requires `dir=` on both lines and fails `/var/run/faillock`. These apply only to RHEL
  8.0 and 8.1
- **36 tests carried CCIs that differ from the benchmark.** Most listed one CCI where V2R9 lists
  two, and seven named a different one (RHEL-08-010090, RHEL-08-010373, RHEL-08-010374,
  RHEL-08-010420, RHEL-08-020031, RHEL-08-030601, RHEL-08-030740). Each CCI list is now set from the
  V2R9 XCCDF. RHEL-08-020310's `Group_Title` is SRG-OS-000480-GPOS-00226, and the titles of
  RHEL-08-010379, RHEL-08-010383 and RHEL-08-010384 keep the benchmark's quotes

- **The GPG check tests missed repositories with no `gpgcheck` and spaced or indented values.**
  RHEL-08-010370's repository test counted only lines matching `gpgcheck=0` with no space, so
  `gpgcheck = 0`, a repository section with no `gpgcheck` line, or one with only a commented line
  passed, where the check text calls a missing option a finding and accepts only `1`. Its `dnf.conf`
  test and RHEL-08-010371's matched only unindented lines. The repository test now reads every
  section of every `/etc/yum.repos.d/*.repo` file and fails any section that does not set
  `gpgcheck=1`; the `dnf.conf` tests read every active line at any indentation, RHEL-08-010371
  accepting `1`, `true` or `yes` as its check text does. The `dnf config-manager --dump` tests are
  unchanged. Under syver 0.16.0 the new tests were right on all 12 fixtures; the old ones were wrong
  on four
- **Four CAT I tests could not report the state they check.** RHEL-08-010275 passed any
  `named.conf` that mentioned crypto-policies, including a commented include; it now passes when
  bind is not installed or the include is active, as the check text says. RHEL-08-010290 asserted
  `-oMACS=` where the backend writes `-oMACs=`, so it failed every compliant host, and it and
  RHEL-08-010291 accepted extra algorithms after the required list. RHEL-08-040171 did not parse
  and, once parsed, ran `grep` without `-r` and failed on the `locks` directory
- **Nine tests passed hosts the check text fails.** RHEL-08-020352 globbed `/home/*.*`, which
  matches no normal home; RHEL-08-030640 accepted any tool once one line began with `root`;
  RHEL-08-010741 compared files to the home directory's group rather than the owner's groups;
  RHEL-08-010690 flagged only quoted paths; RHEL-08-010770 passed when any one file was compliant;
  RHEL-08-030730 passed a second `space_left` line; RHEL-08-040310 passed the stock `aide.conf`;
  RHEL-08-020090 accepted the certmap keys spread across sections; RHEL-08-010740 compared the
  home's UID to its GID instead of the owner's primary group. Each now reads what the check text
  reads and fails on any non-compliant line. RHEL-08-040300 and RHEL-08-040310 resolve every AIDE
  selection line through its rule groups, so a compliant file in any layout passes
- **Four tests could not pass correct output.** RHEL-08-020082 put `exec` on a file resource and
  errored, RHEL-08-030690 expected literal brackets and grepped `/etc/rsyslog/d.*.conf`,
  RHEL-08-020030 asserted the inverse of the check, and RHEL-08-020050 was inverted and did not
  parse. RHEL-08-030690 now greps for `@@` in `rsyslog.conf` and `rsyslog.d` as the check text
  does
- **Stricter or relocated settings failed.** RHEL-08-020260 rejected `INACTIVE=0`, which the check
  text allows. RHEL-08-030070 and RHEL-08-030120 required the literal modes `600` and `700`, so
  `0400` and `0500` failed, and RHEL-08-030070 to RHEL-08-030120 read `/var/log/audit` even when
  `log_file` names another path. They now read `log_file` first and accept any stricter mode. The
  `log_group = root` test moves from RHEL-08-030070 to RHEL-08-030090, whose fix text sets it
- **Not-applicable hosts failed.** RHEL-08-030603 failed a host without USBGuard, RHEL-08-010680 a
  host using local resolution with an empty `resolv.conf`, and the seven IPv6 tests (RHEL-08-040210,
  RHEL-08-040240, RHEL-08-040250, RHEL-08-040260, RHEL-08-040261, RHEL-08-040262, RHEL-08-040280) a
  host with IPv6 disabled. Each now passes in the not-applicable case and checks fully otherwise.
  RHEL-08-040120 to RHEL-08-040122 also check the `/etc/fstab` entry for `/dev/shm`, as the check
  text does. Under syver 0.16.0 every changed test was run against compliant and non-compliant
  planted states, and a full run adds 11 tests with no file errors
- **RHEL-08-010770 and RHEL-08-020180 skipped root.** Both selected accounts with UID 1000 or above,
  so root dotfiles at 0644 and a root minimum password age of 0 or blank passed. SCC 5.16 fails both
  on root, and the RHEL-08-020180 check text covers each user account. Both now include UID 0. With
  states planted in a Rocky 8 container, the old tests passed a violation on root alone and the new
  ones fail it; compliant hosts, violations by ordinary users and nologin system accounts give the
  same result as before
- **RHEL-08-010020 failed the policy the role now sets, and was looser than the check text on the
  policy contents.** The role applies `FIPS:STIG`, because under plain `FIPS` the RHEL 8 back end
  still offers CBC ciphers and `hmac-sha1` to SSH, which fails the CAT I controls RHEL-08-010290 and
  RHEL-08-010291. The policy name test now accepts `FIPS` or `FIPS:STIG` and no other subpolicy;
  the V2R9 check text names `FIPS` only, so `FIPS:STIG` is a documented deviation. SCC 5.16 with
  the V2R9 content passes RHEL-08-010020 under both. The `CURRENT.pol` test required only three of
  the seven hashes the check text lists, did not fail `SHA1` and failed a `min_rsa_size` above
  2048. It now requires all seven, fails `SHA1` and accepts any size of at least 2048
- **Five tests failed a compliant host.** RHEL-08-010040 and RHEL-08-010060 put
  `rhel8stig_logon_banner` in `contents: [ ... ]`, so the banner was split at its commas and a
  piece that spans a line break never matched; with this repository's own list default the matcher
  stopped with "HavePatterns matcher expects patterns to be a string". RHEL-08-010050 quoted the
  variable, so the list printed as one bracketed string that the graphical banner file never
  contains. `rhel8stig_logon_banner` is now one item per banner paragraph, and the three tests
  keep the `file` resource and list the paragraphs with `range`; a single string from an older
  role still renders as one pattern. A paragraph wrapped across lines does not match. RHEL-08-010297
  expected the SSH client ciphers in an order the check text does not use, and its trailing `.*`
  let extra ciphers pass; it now requires exactly
  `aes256-gcm@openssh.com,aes256-ctr,aes128-gcm@openssh.com,aes128-ctr`. RHEL-08-010019 passed the
  key's description to `gpg` as arguments, so the shell read its angle brackets as redirections and
  `gpg` never ran; it now reads the fingerprint of the key file `rpm_gpg_key` with a temporary
  keyring, and a `package` test checks that the `os_gpg_key_pubkey_name` key is installed. That
  variable has a Red Hat default in `vars/STIG.yml`, so a standalone run no longer stops on an
  undefined variable. On a hardened Rocky 8.10 VM the old RHEL-08-010019, 010040, 010060 and 010297
  tests failed and the new ones pass; in a Rocky 8 container, planted bad banners (including the
  graphical one), cipher lists and keys fail

## STIG V2R8 - 2026 October - Goss documentation links

- **three documentation links pointed at the pre-fork repository.** `README.md` and two references
  in `docs/Security_remediation_and_auditing.md` sent readers to `github.com/aelsabbahy/goss`,
  which is not where this content's binary comes from. They now point at `github.com/krameff/goss`,
  matching the paired remediation role. The README's deep link dropped its `#patterns` anchor: the
  fork's documentation lives at `docs/index.md` rather than `docs/manual.md`, and a deep link that
  cannot be confirmed is worse than a working link to the page
- **deliberately not changed: the pinned `v0.3.16` download URLs** in the same document. Those name
  a specific release of the pre-fork project, and the fork is not assumed to publish matching
  artifacts under that tag, so rewriting them would turn stale links into broken ones

## STIG V2R8 - 2026 October - Benchmark version string moved to the dotted form

- the parent company name is Quantum Sky, not Tyto Athene. Renamed in `LICENSE`, the only place this
  repository carried it. Deliberately not renamed: existing entries in this file, which record what
  was true when written
- `CONTRIBUTING.rst` becomes `CONTRIBUTING.md`, carrying the current Ansible-Lockdown contributing
  guide and matching the sibling audit roles. The canonical header is `Contributing to
  Ansible-Lockdown Projects`, with each of the five sections appearing once
- **`run_audit.sh` built its content path from OS detection.** It derived `os_vendor` by probing
  `/etc/os-release`, `uname` and `hostnamectl`, and `os_maj_ver` from `VERSION_ID`, then assembled
  `audit_content_version` from the pair. This audit is single-OS by design - `BENCHMARK_OS=RHEL8` is
  set in the header - so a stripped or unusual `/etc/os-release` could silently build a path to
  content that does not exist. The path is now built straight from `BENCHMARK_OS`, removing the
  failure class rather than adding another fallback for it, and matching the rest of the STIG RHEL
  Fleet. 20 lines shorter, `bash -n` clean, help output unchanged

- the benchmark version string changes from `v2r8` to `v2.8.0`, and this content is published on a
  new `benchmark_v2.8.0` branch. `benchmark_v2r8` is left in place and unchanged, so any remediation
  role still pointing at the old string keeps resolving; nothing is cut over by this alone. Updated
  in the three places that state it: `vars/STIG.yml`, `run_audit.sh` (`BENCHMARK_VER`) and
  `README.md`
- **RHEL-08-020060 passed hosts that the benchmark fails.** The `idle-delay` check accepted any
  value from 1 to 900 seconds, but V2R8 requires 600. A graphical session locking after 15 minutes
  rather than 10 was reported compliant. The paired remediation already writes
  `idle-delay=uint32 600`, so only this content was stale, carrying a threshold from an earlier
  revision. The ceiling is now 600
- six test titles did not match the V2R8 wording. Two were alarming on their face and turned out to
  be label-only: RHEL-08-020310 was titled for password character classes while correctly checking
  `FAIL_DELAY`, which is its actual control, and RHEL-08-030181 was titled for the audit package
  while correctly asserting the `auditd` service is running and enabled. Their checks were right and
  their labels were wrong. Titles now carry the benchmark text with its quotation marks removed, and
  the per-resource qualifier suffixes are preserved
- the dotted form matches the convention the Ubuntu audit content already uses, where a `vXrY`
  remediation pairs with a `vX.Y.0` audit branch

## STIG V2R8 - 2026 July - Benchmark V2R8 Upgrade

- V2R8 benchmark bump (366 -> 369 controls; +3 added, 0 removed). vars/STIG.yml + run_audit.sh `BENCHMARK_VER` v2r8 (BENCHMARK_OS=RHEL8 kept); README banner v2r8 / 01 Jul 2026
- Added goss files RHEL-08-040221 (net.ipv4.conf.all.log_martians), 040222 (net.ipv4.conf.default.log_martians) and 040287 (net.ipv4.conf.default.rp_filter) with full V2R8 meta + `RHEL_08_040221/040222/040287` toggle defaults in vars/STIG.yml (the goss.yml `cat_2/RHEL-08-040000_040400/*.yml` glob already includes them)
- Mirrored the remediation V2R8 changes: RHEL-08-030610 audit-config mode check tightened to 0600, RHEL-08-040172 drop-in path -> `.conf`, RHEL-08-010490 SSH host-key mode check -> 0600 + title, RHEL-08-040220 and RHEL-08-010120 titles reconciled to V2R8
- 12 Rule_ID revisions bumped to their V2R8 values (context-aware, anchored to the STIG ID)
- run_audit.sh hygiene for krameff goss v0.5.0: version parse `awk 'NR==1{print $NF}'` (2-line banner), empty-value BENCHMARK_OS fallback for os_vendor/os_maj_ver, and fixed the "does not met" -> "does not meet" typo; README goss link goss-org -> krameff

## STIG V2R7 - 2026 May QA updates

- Renamed `Changelog.MD` to canonical `CHANGELOG.md`
- CONTRIBUTING.rst: rebranded to "Ansible-Lockdown Projects"
- vars/STIG.yml: aligned placeholder values for `rhel8stig_remotelog_server`, `rhel8stig_remotelog_server_port`, `rhel8stig_remotelog_server_protocol` with remediation defaults so out-of-the-box audit checks the same values remediation applies
- vars/STIG.yml: kept `rhel8stig_boot_superuser` at `root` to match the baseline-system value the audit checks against
- run_audit.sh: anchored `VERSION_ID=` grep with `^` to drop the redundant `-w` flag (BSD-grep compatibility)
- RHEL-08-020031 lock-delay test: fixed inverted regex `!/^uint32 [1-5]$/` (rejected legitimate 1-5 values) to positive `/^uint32 [0-5]$/`; dropped malformed `!/^lock-delay=uint32 ^([6-9]...)$/` (stray `^` made the regex match nothing, silently masking out-of-bounds values); broadened positive lock-delay regex to `[0-5]` per XCCDF "5 or less"
- 11 cross-pasted/wrong goss titles aligned verbatim to V2R7 XCCDF: 010121 (FIPS hashing -> null passwords), 010130 (password-auth file -> shadow password suite), 010141 (UEFI auth -> UEFI unique superusers name), 010150 (UEFI title -> BIOS rule), 010201 (generic SSH timeout -> 10-min unresponsive), 010460/010470 (VulnDiscussion paragraph -> rule title), 010610 (typo "prevent ode" -> "prevent code"), 020080 (generic -> lock-delay override), 020082 (idle-delay -> lock-enabled), 020352 (unnecessary accounts -> umask=077)
- RHEL-08-020080 first goss test: corrected meta `Vul_ID: V-230347` -> `V-230354` to match Rule_ID `SV-230354r...` (was a stale paste from sibling 020030)
- RHEL-08-020060 idle-delay test: replaced inverted-only negative `!/^idle-delay=uint32 900/` with positive bounded match `/^idle-delay=(uint32 )?([1-9]|[1-9][0-9]|[1-8][0-9]{2}|900)$/` per XCCDF "If 'idle-delay' is set to '0' or a value greater than '900', this is a finding" - previously the audit FAILED when value was correctly set to 900, the XCCDF-prescribed value
- RHEL-08-010141 + RHEL-08-010201 Rule_ID bumped to V2R7 revisions (`SV-244521r1137691_rule`, `SV-244525r1017331_rule`) - missed by the prior bulk sweep
- RHEL-08-040279 Vul_ID typo `V-24533` -> `V-244553` to match Rule_ID `SV-244553r...` (2 occurrences in the file)
- vars/STIG.yml: removed dead toggle `RHEL_08_030210` (not in V2R7 XCCDF, no goss test consumes it, no rem-side counterpart) - surfaced by cross-repo toggle-parity audit
- vars/STIG.yml: fixed doubled-prefix typo `RPM-GPG-KEY-RPM-GPG-KEY-redhat-release` -> `RPM-GPG-KEY-redhat-release` (broke RHEL-08-010019 GPG key fingerprint check)
- RHEL-08-040172 goss: fixed path from `/etc/systemd/system.conf` (base file) to `/etc/systemd/system.conf.d/55-CtrlAltDel-BurstAction` (drop-in file the rem actually writes); audit was failing because the base file never gets touched
- RHEL-08-010040 goss banner-content check: path `/etc/motd` -> `/etc/issue` to match the file the rem writes (motd is post-login, issue is pre-login banner per the XCCDF SSH-banner intent)
- RHEL-08-010150 Rule_ID revision bump `SV-230235r1017054_rule` -> `SV-230235r1137691_rule` (missed by bulk sweep and prior verification pass)
- vars/STIG.yml: added 7 missing `RHEL_08_*` toggle definitions (010015, 010270, 010275, 010280, 010472, 020360, 030655) - their goss test files gate on `{{ if .Vars.RHEL_08_<id> }}` against previously-undefined vars; tests would silently skip under strict mode
- vars/STIG.yml: reverted `rhel8stig_boot_superuser` default `root` -> `bootloader_admin` to match the rem-side revert (rem asserts the boot superuser must NOT be an existing system user; `root` exists on every host and hard-fails the rem on real systems). Defense-in-depth: GRUB superuser should be distinct from login accounts.

## STIG V2R7 May 2026

- Updated benchmark_version to v2r7 in vars/STIG.yml
- Updated BENCHMARK_VER to v2r7 in run_audit.sh
- Updated README to reference V2R7 release
- Updated Rule_ID revision tags for 24 goss test files to V2R7 values
- Promoted 6 rules from cat_2 to cat_1 (medium -> high severity):
  - RHEL-08-010275 (SV-279931r1184237) - DOD-approved encryption in bind package
  - RHEL-08-010280 (SV-279930r1184239) - IP tunnels FIPS 140-3 cryptographic algorithms
  - RHEL-08-010290 (SV-230251r1184240) - SSH server MACs FIPS 140-2 validated algorithms
  - RHEL-08-010291 (SV-230252r1184241) - SSH server DOD-approved encryption ciphers
  - RHEL-08-010296 (SV-272482r1184242) - SSH client MACs FIPS 140-3 validated algorithms
  - RHEL-08-010297 (SV-272483r1184243) - SSH client ciphers FIPS 140-3 validated algorithms
- Demoted 1 rule from cat_1 to cat_2 (high -> medium severity):
  - RHEL-08-040010 (SV-230492r1184277) - EPEL repository packages

## QA Fixes February 2026

- Added `---` document marker to goss.yml for YAML compliance.
- Fixed malformed CCI values: `CCI-00044` corrected to `CCI-000044` across 16 files (RHEL-08-020010 through RHEL-08-020028).
- Fixed malformed CCI values: `CI-002238` corrected to `CCI-002238` in RHEL-08-020027 and RHEL-08-020028.
- Added missing CCI field to RHEL-08-010297 (CCI-001453) and RHEL-08-020012 (CCI-000044).
- Fixed Rule_ID prefix in RHEL-08-040340: `V-230555r1017317_rule` corrected to `SV-230555r1017317_rule`.
- Fixed Group_Title in RHEL-08-010171: `GPOS-000689` corrected to `GPOS-00068` (consistent with all other SRG-OS-000134 references).
- vars/STIG.yml: Fixed duplicate `RPM-GPG-KEY-` prefix in `rpm_gpg_key` value.
- vars/STIG.yml: Fixed Oracle example section (was copy of Alma with wrong values).
- vars/STIG.yml: Standardized commented examples to use `gpg_keys:` (plural) matching active config.
- vars/STIG.yml: Fixed comment typo `RHEL_08_101120` to `RHEL_08_010120`.
- vars/STIG.yml: Added missing variable definitions for `rhel8stig_banner_file`, `os_gpg_key_pubkey_content`, and `os_gpg_key_pubkey_name`.
- run_audit.sh: Fixed unquoted variables (`$MAX`, `$FORMAT`, `$GROUP`).
- Removed leading blank line from RHEL-08-010673.yml.
- Renamed `cat_2/RHEL-08-020000_020353` to `cat_2/RHEL-08-020000_020360` to match actual file range, updated goss.yml reference.

## STIG V2R6 January 2026

- Aligned vars/STIG.yml with Private-RHEL8-STIG defaults/main.yml and goss template.
- benchmark_version updated to v2r6.
- RHEL-08-010015 - New CAT1 audit check: crypto-policies package installed (SV-279933r1156352_rule).
- RHEL-08-010020 - Crypto-policies implementation (FIPS 140-3 systemwide policy); check aligned to V2R6.
- RHEL-08-010030 - Moved from CAT2 to CAT1 section in vars/STIG.yml (task file already in cat_1/).
- RHEL-08-010149 - Corrected metadata Cat: 1 to Cat: 2 in audit task file.
- RHEL-08-010270 - New CAT1 audit check: cryptographic policy must not be overridden (SV-279932r1156349_rule).
- RHEL-08-010275 - New CAT2 audit check: DOD-approved encryption in bind package (SV-279931r1156346_rule).
- RHEL-08-010280 - New CAT2 audit check: IP tunnels FIPS 140-3 cryptographic algorithms (SV-279930r1156343_rule).
- RHEL-08-010287 - Removed (rule not in V2R6; redundant with crypto-policies).
- RHEL-08-010290 - SSH server MACs: title FIPS 140-2 → FIPS 140-3, Rule_ID SV-230251r1155370_rule.
- RHEL-08-010291 - SSH server ciphers: title and check aligned to FIPS 140-3, Rule_ID SV-230252r1155364_rule, cipher order per V2R6.
- RHEL-08-010293 - Removed (rule not in V2R6; OpenSSL requirement controlled by crypto-policies).
- RHEL-08-010294, 010295, 040342 - Removed (rules not in V2R6; crypto-policies).
- RHEL-08-010472 - New CAT3 audit check: rng-tools package installed (SV-244527r1017333_rule).
- RHEL-08-010660 - Removed (rule not in V2R6).
- RHEL-08-020000, 020340 - Removed (rules not in V2R6.
- RHEL-08-020360 - New CAT2 audit check: shell session TMOUT 10 min inactivity (SV-279929r1156340_rule).
- RHEL-08-030210 - Removed (not in V2R6 or Private-RHEL8-STIG).
- RHEL-08-030655 - New CAT2 audit check: audit cron scripts/executables (SV-274877r1106148_rule).
- Rule_IDs updated to V2R6 for: 010296, 010297, 010350, 010572, 010580, 010630, 010640, 010650, 010670, 010671, 010673, 010700, 010800, 020060, 040070, 040140, 040172, 040370, 010455, 010672, 010674, 010675, 020015, 040010, 040282, 040285.
- Title/check aligned to V2R6: 040010 (EPEL repo check, title); 020060 (title: 15 min session lock); 010350 (title: group-owned by root); 040070 (title: automounter disabled).

## STIG V2R3 April 2025

Many controls Rule ID updated
Other metadata updated where required
Updated some regex expressions
- RHEL-08-101030 - Moved to CAT1
- RHEL-08-010296 - Added Client ssh MACs control.
- RHEL-08-010297 - Added Client ssh Cipher control.
- RHEL-08-010455 - Added requirement.
- RHEL-08-020103 - removed
- RHEL-08-020104 - removed

## STIG V2R2 January 2025

Rule IDs updated for listed controls after changes in control

- RHEL-08-010030 - moved from CAT2 to CAT1 control
- RHEL-08-010130 - hashing round increase min from 5000 to 100000
- RHEL-08-010290 - MAC reordered
- RHEL-08-010291 - Ciphers reordered
- RHEL-08-010292 - RuleID
- RHEL-08-010680 - RuleID

## STIG V2R1 October 2025

Rule IDs updated for all controls
NIST Control ID associations added

- RHEL-08-010350 - command updated
- RHEL-08-010472 - Not Applicable if FIPS
- RHEL-08-020035 - version 8.7+
- RHEL-08-020039 RHEL-08-020040 RHEL-08-020041 RHEL-08-020042, RHEL-08-020070 - TMUX removed
- RHEL-08-020220, RHEL-08-020221 - remember not required for PAM
- RHEL-08-020320 - Updated Check and Fix
- RHEL-08-030603, RHEL-08-040139, RHEL-08-040140, RHEL-08-040141 - Rules updated Ok if no USB peripherals
- RHEL-08-040284
- RHEL-08-040370
- RHEL-08-010001 - removed as not a NIST value

## STIG V1R14 April 2024

Updated Rule IDs

- CAT I
  - RHEL-08-020330 - CAT1
- CAT II
  - RHEL-08-010040
  - RHEL-08-010070
  - RHEL-08-010200
  - RHEL-08-010201
  - RHEL-08-010423
  - RHEL-08-010520
  - RHEL-08-010521
  - RHEL-08-010522
  - RHEL-08-010550
  - RHEL-08-010830
  - RHEL-08-020350
  - RHEL-08-040161
  - RHEL-08-040340
  - RHEL-08-040341

## STIG V1R13 24th Jan 2024

Rule ID updated

- 010001
- 020250
- 020290
- 040090

CAT II

- 020035 - updated rule and added handler for logind restart
- 040020 - /bin/false update and Rule ID update
- 040080 - /bin/false and Rule ID - updated test
- 040111 - /bin/false and Rule ID - updated test

CAT III

- 040021 - /bin/false and Rule ID
- 040022 - /bin/false and Rule ID
- 040023 - /bin/false and Rule ID
- 040024 - /bin/false and Rule ID
- 040025 - /bin/false and Rule ID
- 040026 - /bin/false and Rule ID

## STIG V1R12 25th Oct 2023

Updated to use goss 0.4.4
many controls updated, duplicates identified and resolved

run_audit.sh updated
directory renamed

- 010020
- 010471
- 030741
- 030742
- 040400

## STIG V1R11 26th July 2023

Controls updated

- CAT2:
  - 010030 - Rule ID
  - 010200 - Rule ID
  - 010201 - Rule ID
  - 010290 - Rule ID and SSH MACs updated
  - 010291 - Rule ID and SSH Ciphers updated
  - 010770 - Rule ID
  - 020035 - Rule ID
  - 020041 - Rule ID and tmux script update
  - 030690 - Rule ID and protocol options added
  - 040159 - Rule ID
  - 040160 - Rule ID
  - 040342 - Rule ID and SSH KEX algorithms updated

- CAT3
  - 010471 - Rule ID

## STIG V1R10 27th April 2023

- Added new controls
  - RHEL-08-10019
  - RHEL-08-10358
- updated control IDs
  - RHEL-08-10360
  - RHEL-08-10540
  - RHEL-08-10541
  - RHEL-08-10544
  - RHEL-08-10800
  - RHEL-08-20040
  - RHEL-08-20100
  - RHEL-08-20101
  - RHEL-08-20102
  - RHEL-08-20103
  - RHEL-08-20220
  - RHEL-08-20221
  - RHEL-08-20270
  - RHEL-08-30070
  - RHEL-08-40150

## STIG V1R9 23 Jan 2023

- update to run_audit.sh to allow for Oracle Linux
- alignment with STIG release with remediation
- some tests extended to check for more options
- fixed banner variable

## STIG V1R8 22nd Oct 2022

- auditd outfile name change to include benchmark name
- new Rule ID for listed

- CAT 1
  - RHEL-08-010000
  - RHEL-08-020330 - added ssh_config.d path & stdout check

- CAT 2
  - RHEL-08-010040 - added ssh_config.d path & stdout check
  - RHEL-08-010090 - Title update
  - RHEL-08-010200 - added ssh_config.d path & stdout check
  - RHEL-08-010201 - added ssh_config.d path & stdout check
  - RHEL-08-010360
  - RHEL-08-010372
  - RHEL-08-010373
  - RHEL-08-010374
  - RHEL-08-010383
  - RHEL-08-010384
  - RHEL-08-010400
  - RHEL-08-010430
  - RHEL-08-010500 - added ssh_config.d path & stdout check
  - RHEL-08-010510 - added ssh_config.d path & stdout check
  - RHEL-08-010520 - added ssh_config.d path & stdout check
  - RHEL-08-010521 - added ssh_config.d path & stdout check
  - RHEL-08-010522 - added ssh_config.d path & stdout check
  - RHEL-08-010550 - added ssh_config.d path & stdout check
  - RHEL-08-010671 - updated regex
  - RHEL-08-010830 - added ssh_config.d path & stdout check
  - RHEL-08-020090 - Initial
  - RHEL-08-020104
  - RHEL-08-020110
  - RHEL-08-020120
  - RHEL-08-020130
  - RHEL-08-020140
  - RHEL-08-020150
  - RHEL-08-020160
  - RHEL-08-020170
  - RHEL-08-020190
  - RHEL-08-020221
  - RHEL-08-020230
  - RHEL-08-020280
  - RHEL-08-020300
  - RHEL-08-020350 - CCI update
  - RHEL-08-020352 - update test
  - RHEL-08-040137 - updated tests for versions and rule id
  - RHEL-08-040161 - added ssh_config.d path & stdout check
  - RHEL-08-040209
  - RHEL-08-040210
  - RHEL-08-040220
  - RHEL-08-040230
  - RHEL-08-040239
  - RHEL-08-040240
  - RHEL-08-040249
  - RHEL-08-040250
  - RHEL-08-040259
  - RHEL-08-040260
  - RHEL-08-040261
  - RHEL-08-040262
  - RHEL-08-040270
  - RHEL-08-040279
  - RHEL-08-040280
  - RHEL-08-040281
  - RHEL-08-040282
  - RHEL-08-040283
  - RHEL-08-040284
  - RHEL-08-040285
  - RHEL-08-040286
  - RHEL-08-040340 - added ssh_config.d path & stdout check
  - RHEL-08-040341 - added ssh_config.d path & stdout check
  - RHEL-08-040400 - new control

- CAT 3
  - RHEL-08-010375 - updated check
  - RHEL-08-010376 - updated check
  - RHEL-08-020340 - CCI updated

## STIG V1R7 27th July 2022

- auditd config tests now extended for multiple locations
- pwquality based checks extended for all files
- all files linted for blank line at end of file
- new Rule ID for listed

  - RHEL-08-010372
  - RHEL-08-010373
  - RHEL-08-010375
  - RHEL-08-010376
  - RHEL-08-010379
  - RHEL-08-010380
  - RHEL-08-010383
  - RHEL-08-010384
  - RHEL-08-010430
  - RHEL-08-010671
  - RHEL-08-010672
  - RHEL-08-020041
  - RHEL-08-020104
  - RHEL-08-020110
  - RHEL-08-020120
  - RHEL-08-020130
  - RHEL-08-020140
  - RHEL-08-020150
  - RHEL-08-020160
  - RHEL-08-020170
  - RHEL-08-020230
  - RHEL-08-020280
  - RHEL-08-020300
  - RHEL-08-030650
  - RHEL-08-040111
  - RHEL-08-040170
  - RHEL-08-040209
  - RHEL-08-040210
  - RHEL-08-040220
  - RHEL-08-040230
  - RHEL-08-040239
  - RHEL-08-040240
  - RHEL-08-040250
  - RHEL-08-040259
  - RHEL-08-040260
  - RHEL-08-040261
  - RHEL-08-040262
  - RHEL-08-040270
  - RHEL-08-040279
  - RHEL-08-040280
  - RHEL-08-040281
  - RHEL-08-040282
  - RHEL-08-040283
  - RHEL-08-040284
  - RHEL-08-040285
  - RHEL-08-040286

## STIG V1R6 27th April 2022

- new Rule ID for all listed

  - RHEL-08-030710
  - RHEL-08-010372
  - RHEL-08-010373
  - RHEL-08-010375
  - RHEL-08-010376
  - RHEL-08-010430
  - RHEL-08-010671
  - RHEL-08-020090
  - RHEL-08-030181
  - RHEL-08-040004
  - RHEL-08-040209
  - RHEL-08-040210
  - RHEL-08-040220
  - RHEL-08-040230
  - RHEL-08-040239
  - RHEL-08-040240
  - RHEL-08-040250
  - RHEL-08-040259
  - RHEL-08-040260
  - RHEL-08-040261
  - RHEL-08-040262
  - RHEL-08-040270
  - RHEL-08-040279
  - RHEL-08-040280
  - RHEL-08-040281
  - RHEL-08-040282
  - RHEL-08-040283
  - RHEL-08-040284
  - RHEL-08-040285
  - RHEL-08-040286

## STIG V1R5 27th January 2022

- New Rule ID for all listed
- os_release variable requirements for new rules. Is set by run_audit script but can be manually set in STIG.yml also.

### Cat 1

- RHEL-08-010121 - new control

### Cat 2

- RHEL-08-010030
- RHEL-08-010090
- RHEL-08-010130 - updated control
- RHEL-08-010131 - no longer required
- RHEL-08-010159 - updated control
- RHEL-08-010160 - updated control
- RHEL-08-010287
- RHEL-08-010294 - updated control
- RHEL-08-010331 - new control
- RHEL-08-010341 - new control
- RHEL-08-010351 - new control
- RHEL-08-010359 - new control
- RHEL-08-010360 - updated control
- RHEL-08-010379 - new control
- RHEL-08-010383 -
- RHEL-08-010384
- RHEL-08-010385 - new control
- RHEL-08-010400 - updated control
- RHEL-08-010560 - no longer required
- RHEL-08-010572
- RHEL-08-020041 - updated control
- RHEL-08-020100 - updated control
- RHEL-08-020101 - new control
- RHEL-08-020102 - new control
- RHEL-08-020103 - new control
- RHEL-08-020104 - new control
- RHEL-08-020140
- RHEL-08-020220 - updated control
- RHEL-08-020221 - new control
- RHEL-08-030200 - updated control joined
- RHEL-08-030210 - Now in 030200
- RHEL-08-030220 - Now in 030200
- RHEL-08-030230 - Now in 030200
- RHEL-08-030240 - Now in 030200
- RHEL-08-030270 - Now in 030200
- RHEL-08-030360 - updated control joined
- RHEL-08-030361 - updated control joined
- RHEL-08-030362 - joined to 030361
- RHEL-08-030363 - joined to 030361
- RHEL-08-030364 - joined to 030361
- RHEL-08-030365 - joined to 030361
- RHEL-08-030380 - joined to 030360
- RHEL-08-030420 - updated control joined
- RHEL-08-030430 - joined to 030420
- RHEL-08-030440 - joined to 030420
- RHEL-08-030450 - joined to 030420
- RHEL-08-030460 - joined to 030420
- RHEL-08-030470 - joined to 030420
- RHEL-08-030480 - updated control joined
- RHEL-08-030500 - joined to 030480
- RHEL-08-030510 - joined to 030480
- RHEL-08-030520 - joined to 030480
- RHEL-08-030490 - updated control joined
- RHEL-08-030530 - joined to 030490
- RHEL-08-030540 - joined to 030490
- RHEL-08-030660
- RHEL-08-040020 - updated control joined
- RHEL-08-040080
- RHEL-08-040090
- RHEL-08-040137
- RHEL-08-040320
- RHEL-08-040321 - new control

### Cat 3



## STIG V1R4 27th October 2021

- new rules
- stig.yml in upper case

## All controls changed have a new Rule ID

### Cat 1

- 010020

### Cat 2

- 010141 & 010149 - added extra check
- 010180 - removed incorporated to 010700
- 010190
- 010295
- 010300
- 010320 - check rewritten
- 010330
- 010372 - check updated
- 010373 - check updated
- 010374 - check updated
- 010384
- 010421 - check updated
- 010422 - check updated
- 010423 - check updated

- 010430 - check updated
- 010690
- 020027 - new control
- 020028 - new control
- 020050
- 020353 - added new check
- 040132
- 040133
- 040134
- 040209 - check updated
- 040210 - check updated
- 040220 - check updated
- 040230 - check updated
- 040239 - check updated
- 040240 - check updated
- 040249 - check updated
- 040250 - check updated
- 040259 - new control
- 040260 - part moved to 040259 & new check
- 040261 - new check
- 040262 - new check
- 040270 - new check
- 040279 - new check
- 040280 - new check
- 040281 - new check
- 040282 - new check
- 040283 - new check
- 040284 - new check
- 040285 - new check
- 040286 - new check

### Cat 3

- 010375 - check updated
- 010376 - check updated
- 030601 - check updated
- 030602 - check updated
- 040004 - check updated
- 040021 - aligned check
- 040022 - aligned check
- 040023 - aligned check
- 040024 - aligned check
- 040025
- 040026

## STIG V1R3 23rd July 2021

stig.yml

- linting
- new rules (see below)
- Added new benchmark metadata to be populated

goss.yml & run_audit.sh

- wrapper script for values and corresponding values for benchmark in goss.yml

## All control changes have a new Rule ID

### CAT-1

- RHEL-08-010000
  - update rule id and title
- RHEL-08-010150
  - moved content to 010149
- RHEL-08-020330
  - updated checks
- RHEL-08-020331
  - new control
- RHEL-08-020332
  - new control

### CAT-2

- RHEL-08-010001
  - new control
- RHEL-08-010049
  - new control
- RHEL-08-010050
  - moved some content to 010049
- RHEL-08-010130
  - moved some content to 010131
- RHEL-08-010131
  - new control
- RHEL-08-010140
  - moved some content to 010141
- RHEL-08-010141
  - new control
- RHEL-08-010149
  - new control
- RHEL-08-010151
- RHEL-08-010152
  - new control
- RHEL-08-010159
  - new control
- RHEL-08-010160
  - moved content to 010159
- RHEL-08-010200
  - moved content to 010201
- RHEL-08-010201
  - new control
- RHEL-08-010287
  - new control
- RHEL-08-010290
  - moved content to 010287
- RHEL-08-010291
  - tidy up
- RHEL-08-010384
- RHEL-08-010390
  - updated
- RHEL-08-010400
  - updated check
- RHEL-08-010422
  - updated check
- RHEL-08-010472
  - new control
- RHEL-08-010490
  - update title
- RHEL-08-010510
  - updated check
- RHEL-08-010521
  - title
  - moved content to 010522
- RHEL-08-010522
  - new control
- RHEL-08-010544
  - new control
- RHEL-08-010571
  - updated to bios boot only check
- RHEL-08-010572
  - new control
- RHEL-08-010700
  - title update
- RHEL-08-010710
- RHEL-08-010731
  - new control
- RHEL-08-010740
  - updated rule
- RHEL-08-010741
  - new control
- RHEL-08-010830
- RHEL-08-020011,
  - updated checks
- RHEL-08-020013
  - updated checks
- RHEL-08-020015
  - updated checks
- RHEL-08-020017
  - updated checks
- RHEL-08-020019
  - updated checks
- RHEL-08-020021
  - updated check
- RHEL-08-020023
  - updated checks
- RHEL-08-020025
  - new control
- RHEL-08-020026
  - new control
- RHEL-08-020031
  - new control
- RHEL-08-020032
  - new control
- RHEL-08-020039
  - new control
- RHEL-08-020040
  - moved some content to 020039
- RHEL-08-020080
  - moved some checks to 020081 & 020082
- RHEL-08-020081
  - new control
- RHEL-08-020082
  - new control
- RHEL-08-030010
  - title change
- RHEL-08-030050
  - updated check
- RHEL-08-030180
  - title updated
- RHEL-08-030181
  - new control
- RHEL-08-030320
- RHEL-08-030630
- RHEL-08-030680
  - package name updated
- RHEL-08-030730
  - moved part check to 030731
- RHEL-08-030731
  - new control
- RHEL-08-040023
  - updated check
- RHEL-08-040100
- RHEL-08-040101
  - new control
- RHEL-08-040135
  - moved some content to 010436 & 010437
- RHEL-08-040136
  - new control
- RHEL-08-040137
  - new control
- RHEL-08-040139
  - new control
- RHEL-08-040140
  - moved some content to 040139 & 040141
- RHEL-08-040141
  - new control
- RHEL-08-040150
  - changes in requirements
- RHEL-08-040159
  - new control
- RHEL-08-040160
  - moved some content to 010459
- RHEL-08-040162
  - Removed
- RHEL-08-040209
  - new control
- RHEL-08-040210
  - moved ipv4 to 040209
  - new title
- RHEL-08-040220
- RHEL-08-040230
- RHEL-08-040239
  - new control
- RHEL-08-040240
  - moved ipv4 to 040239
  - new title
- RHEL-08-040249
  - new control
- RHEL-08-040250
  - moved ipv4 to 040249
- RHEL-08-040270
- RHEL-08-040279
  - new control
- RHEL-08-040280
  - moved ipv4 check to 040279
- RHEL-08-040286
  - new control
- RHEL-08-040370 - Updated CCI mapping

### CAT-3

- RHEL-08-030602
- RHEL-08-030603
