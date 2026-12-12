# Verified UFW runtime probe — engineering report

> Historical report from 5 August 2026, translated into English. Status, planned actions and limitations describe that session, not the current release.

## Objective and scope

The objective was to implement a secure privileged measurement of actual UFW runtime state for Bhola Pulse. The scope was limited to the public repository, probe and collector code, systemd units, packaging, tests, documentation and artifact validation without installing the package.

- Repository: `lbudzynowski/bhola-pulse`
- Branch: `agent/verified-ufw-runtime-probe`
- Base SHA: `90d704ef93167da5f0ac49fc77eec08cb086ab59`
- Implementation HEAD before the report:
  `00dadaa4e3befcfd1b92012c43123ab2d9d65fbe`
- CI dependency fix HEAD: `4c8347dcfdb4d5c69d7d9073da242a864e498b98`
- Functional version: `0.1.2`
- Debian binary version: `0.1.2-1`

There was no open Bhola Pulse PR concerning UFW or the runtime probe. An earlier diagnostic report was used only to establish the cause: insufficient privileges produced `unconfirmed`, which the previous logic incorrectly mapped to `degraded`.

## Architecture

The data pipeline has one narrow privilege boundary:

```text
systemd root oneshot + CAP_NET_ADMIN
  -> /usr/sbin/nft --json list ruleset
  -> JSON and chain graph in memory only
  -> minimal atomic JSON under /run
  -> unprivileged Bhola Pulse collector
```

The probe accepts no arguments, launches no shell and executes one fixed, absolute read-only command. The `nft` timeout is 3 seconds and the unit timeout is 10 seconds. Ruleset stdout exists only in process memory; stderr is directed to `/dev/null`. The complete ruleset is never logged, stored or returned.

The parser builds a chain graph from nftables JSON. It recognises strictly named UFW chains, `jump` and `goto`, actual base chains and the `input` hook. An `active` result requires a UFW chain reachable from the input hook that contains runtime rules. An empty reachable chain is `inactive`; orphaned artifacts or an inconsistent graph are `unconfirmed`. Empty, malformed or oversized output is `error`, never `inactive`.

## Threat model

The primary protection objectives are:

- Integrity of the host ruleset and UFW configuration;
- Confidentiality of rules, addresses, ports, interfaces, comments and counters;
- No general command interface across the root/user boundary;
- Integrity of the status file consumed by an unprivileged user;
- Collector resilience to symlinks, TOCTOU, partial writes, invalid permissions, ownership, schema, types, enums and timestamps;
- Preservation of the actual host network namespace.

An unprivileged attacker cannot write the runtime directory or file. The collector does not trust the path alone: it uses `lstat()` on the parent and file, rejects symlinks, non-regular files, additional hard links, group/world write permissions, incorrect ownership and oversized files. It then opens with `O_NOFOLLOW`, compares `fstat()` with the previously observed inode and reads at most 4097 bytes.

Root remains outside the full protection model: root can modify the unit, probe, ruleset or trusted file. The mechanism limits process privileges and data exposure, but does not defend a host against an already compromised root account.

## Privilege boundary

Only `bhola-pulse-ufw-probe.service` runs as root. Its `CapabilityBoundingSet` contains only `CAP_NET_ADMIN`; ambient capabilities are empty. The dashboard, launcher, provider, Python and `nft` binary receive no capabilities, setuid, Polkit or sudoers rules.

There is no D-Bus, socket, API or user argument interface. `PrivateNetwork=yes` is deliberately absent because the probe must see the host network namespace. The unit restricts address families to `AF_UNIX AF_NETLINK` and blocks IP addresses.

The local systemd version was `255.4-1ubuntu8.16`; all directives used are supported by that version. Offline `systemd-analyze security` reported exposure `1.4 OK`. The intentionally accepted point concerning `UMask=0022` follows from the requirement for the unprivileged dashboard to read the minimal 0644 file.

## Files and units

Key files:

- `src/bhola_ufw_probe.py` — probe, parser and atomic writer;
- `src/bhola_services.py` — trusted reader and collector mapping;
- `packaging/systemd/bhola-pulse-ufw-probe.service`;
- `packaging/systemd/bhola-pulse-ufw-probe.timer`;
- `tests/fixtures/ufw/` and `tests/test_ufw_probe.py`;
- `tests/test_services.py`;
- `tests/test_systemd_packaging.py`;
- `docs/ufw-runtime-probe.md`;
- `scripts/build-deb.sh` and `debian/build-pr-source`;
- `.github/workflows/ci.yml` and `.github/workflows/source-package.yml`.

The service uses `Type=oneshot`, `RuntimeDirectory=bhola-pulse`, mode 0755, `RuntimeDirectoryPreserve=yes` and the sole write allow-list `/run/bhola-pulse`. The timer performs its first measurement after 15–20 seconds and subsequent measurements approximately every 45–50 seconds. systemd does not launch a parallel instance of an active oneshot. There are no network dependencies, catch-up runs or retry loops.

Hardening includes `NoNewPrivileges`, `ProtectSystem=strict`, protection of home directories, devices, kernel tunables/modules/logs, control groups, clock and hostname, `MemoryDenyWriteExecute`, `RestrictSUIDSGID`, `RestrictRealtime`, `RestrictNamespaces`, `ProtectProc=invisible`, `ProcSubset=pid`, native syscall architecture and a deny-list of unnecessary syscall classes.

## Runtime file schema

Path: `/run/bhola-pulse/ufw-status.json`.

```json
{
  "schema_version": 1,
  "observed_at_epoch": 0,
  "config": "enabled",
  "runtime": "active",
  "verified": true,
  "source": "nftables",
  "detail": "verified_runtime_active"
}
```

Maximum size is 4096 bytes. All string values use closed enums. The `detail` field is a justified extension needed to distinguish verified evidence from timeout, command failure, parser failure or inconsistency.

The writer creates a temporary file in the same directory, sets mode 0644, writes and flushes it, calls `fsync()`, atomically replaces the target through `os.replace()` and calls `fsync()` on the directory. Neither directory nor file is writable by group/other.

The JSON contains no ruleset, stdout, stderr, address, port, interface, comment, counter, hostname, username, machine ID, secret or home path.

## Status mapping

Freshness threshold: 120 seconds; future timestamp tolerance: 5 seconds.

| Evidence | Status | Confidence | Detail |
| --- | --- | --- | --- |
| Configuration disabled | `off` | high | `config_disabled` |
| Enabled + fresh verified active | `ok` | high | `verified_runtime_active` |
| Enabled + fresh verified inactive | `degraded` | high | `verified_runtime_inactive` |
| Missing file | `unknown` | low | `probe_missing` |
| Stale file | `unknown` | low | `probe_stale` |
| Unsafe or invalid file | `unknown` | low | `probe_invalid` |
| Timeout or probe error | `unknown` | low | `probe_error` |
| Orphaned or inconsistent runtime | `unknown` | low | `probe_unconfirmed` |

The key regression is explicitly covered by a test: `permission denied` does not mean `degraded`. A development checkout without the system probe safely reports `unknown` and does not attempt to run `nft` as a user.

## Tests

The complete `scripts/check.sh` succeeded:

- Privacy check;
- Compileall of source and tests;
- 116 unit tests;
- Provider self-check;
- Shell syntax.

Fixture-based probe tests cover active, inactive, empty connected UFW chains, orphaned chains, a hook without UFW, inconsistent graphs, malformed and empty JSON, timeouts, nonzero exits, oversized output, missing executable, atomic writing, temporary file cleanup and minimal private JSON.

Collector tests cover fresh active/inactive results, disabled configuration, missing and stale files, symlinks, non-regular files, group/world write permissions, oversized files, ownership/parent checks, schema, enums, future timestamps, partial writes, probe errors and absence of unjustified `degraded` results.

Systemd and packaging tests cover directive semantics, the sole capability, host namespace, timer, isolated-root `systemd-analyze verify`, payload paths, permissions and prohibited mechanisms.

## Validation results

- `bash scripts/check.sh`: PASS, 116 tests.
- `python3 -m unittest discover -s tests -v`: PASS, 116 tests.
- `python3 scripts/privacy-check.py`: PASS, 68 tracked files before this report.
- `git diff --check`: PASS.
- Isolated-root `systemd-analyze verify`: PASS.
- Offline `systemd-analyze security`: PASS, exposure `1.4 OK`.
- Static scan for privilege boundaries, nft mutation and full-output logging: PASS.
- Binary package `0.1.2-1`: built and inspected without installation.
- Unsigned Noble PR source package: build, extraction and binary rebuild PASS.
- Unsigned Resolute PR source package: build, extraction and binary rebuild PASS.
- Each source rebuild repeated all 116 tests: PASS.
- Source/binary metadata scan for private home paths and local usernames: PASS.
- Original tar ownership and modes: normalised to `root/root`, 0644/0755.
- Debhelper lifecycle: postinst enable/start, prerm stop, postrm purge of timer state — PASS.
- First push CI run: standard checks PASS, binary build FAIL because `build-essential:native` was missing from the workflow tool installation step.
- CI fix: workflow installs the complete declared tool set, `build-essential debhelper`, in the binary and release jobs; the subsequent result was to be recorded in the draft PR.

Debhelper was not installed on the host. For local validation, public `.deb` packages were downloaded to a temporary directory and extracted without registering them with dpkg.

## Packaging and versioning

`nftables` changed from `Recommends` to `Depends` because the mandatory system probe requires `/usr/sbin/nft`. `iputils-ping` remains `Recommends`. No manual maintainer scripts were added; debhelper 13 generates unit lifecycle handling through `dh_installsystemd`.

`VERSION` and the upstream version are `0.1.2`, and the Debian changelog version is `0.1.2-1`. The direct release builder generates `bhola-pulse_0.1.2-1_all.deb` and `SHA256SUMS`.

The fail-closed PPA builder remains pinned to the verified immutable SHA of release 0.1.1 and correctly rejects the 0.1.2 payload. A separate `debian/build-pr-source` generates only unsigned `~pr1~` CI artifacts. The pin was not changed to a branch or moving ref.

## Risks and limitations

- The parser establishes structural attachment and presence of UFW rules; it does not attempt to prove the complete semantics of every rule or the effectiveness of policy for a particular packet.
- The probe requires `CAP_NET_ADMIN` because the kernel requires it to read the actual ruleset. Risk is limited by the short-lived process, fixed command, bounding set and sandbox.
- Results can remain valid for 120 seconds, an explicit trade-off between timer-delay tolerance and freshness.
- `RuntimeDirectoryPreserve=yes` retains the result after the oneshot exits. The file is volatile and disappears on host reboot, but can remain after the unit stops; the collector rejects it after 120 seconds.
- Units were not installed or started by the host systemd. Complete runtime validation of the capability and host netlink remained a post-installation step for the signed package.
- Merging a version change to `main` could trigger the existing GitHub Release workflow. The draft PR was not to be merged before explicit release approval.

## Subsequent deployment plan at the time

1. Obtain green CI and finish reviewing the draft PR.
2. Explicitly approve release 0.1.2 before merging, and separately update the PPA pin only to a verified immutable commit/tag.
3. Build, sign and publish according to project policy; verify tag, checksum and payload.
4. Record the installed version and retain the verified 0.1.1 package.
5. Install 0.1.2-1 through APT.
6. Verify timer, service, `CapabilityBoundingSet`, `NoNewPrivileges`, absence of `PrivateNetwork`, `systemd-analyze verify` and `systemd-analyze security`.
7. Observe two intervals, inspect only the minimal status file and its owner/mode/size, then run `bhola-pulse --check`.
8. Do not change UFW/nftables rules during deployment.

## Rollback

The historical plan called for installing the previously verified 0.1.1 package through APT, reloading systemd if APT did not do so, confirming that the timer was not active and running `bhola-pulse --check`. The original report expected the generated debhelper scripts to stop and disable the timer on downgrade/removal; the later [deployment report](2026-08-05_2308_deploy-bhola-pulse-0.1.2.md) identifies the downgrade lifecycle caveat and the need for explicit timer verification.

The old collector ignores any remaining file under `/run`; it is volatile and disappears on reboot. Complete removal uses `apt purge bhola-pulse`. Rollback must not change UFW or nftables policy.

## Actions not performed during this session

- Package installation;
- Copying units into the system directory;
- `systemctl enable`, `start`, `restart` or `daemon-reload`;
- Privileged `nft list ruleset`;
- Reading or publishing the actual host ruleset;
- Changes to UFW, nftables, systemd, services or host configuration;
- Creating a tag or GitHub Release;
- Signing or uploading the source package;
- Running `dput` or publishing to the PPA;
- Merging the PR or marking it ready.

## Session safety confirmation

The session changed only files in the new repository checkout and ignored local build/test artifacts. No packages were installed and no system state of the host, UFW, nftables or systemd was changed. No tag, release or PPA publication was created.
