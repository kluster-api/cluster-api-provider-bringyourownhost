# Known issues

Open problems found while reviewing commit `bc0c05d` on 2026-12-30. Line numbers refer to that
commit. The numbered issues are in the suggested order of fixing. Each entry says whether the problem
was reproduced or only read from the code. The workarounds for issues 1 and 3 were tested, the others
were not. Remove an entry in the pull request that fixes it.

## 1. Machines can wait up to 17 minutes after a host registers

When no host is free, `attachByoHost` returns a 10-second retry together with an error
(`controllers/infrastructure/byomachine_controller.go:695`). controller-runtime ignores the retry
delay when it gets an error. It backs off instead, doubling the delay from 5 ms up to 1000 seconds.
A new host doesn't wake the machine either, because `ByoHostToByoMachineMapFunc` skips hosts that
have no `machineRef`.

- **Reproduced:** a host that registered 22 seconds after the machine was created was attached 19
  seconds later. The longer a machine has waited, the longer this delay gets.
- **Workaround:** change any annotation on the `ByoMachine`, which triggers a retry at once:

  ```bash
  kubectl annotate byomachine <name> -n <namespace> retry="$(date +%s)" --overwrite
  ```

- **Fix:** return the 10-second retry without the error, and make the caller (line 299) stop when it
  gets one. Removing only the error makes the controller panic, because the caller then uses a host
  that was never assigned. With both changes, the machine retried every 10 seconds in the same test.
  Four assertions in `byomachine_controller_external_test.go` expect the error (lines 180, 672, 710
  and 856). Waking waiting machines when a free host appears would remove the delay completely.

## 2. A short outage can leave the agent stopped

If the agent can't reach the management API when it starts, it logs the error and exits
(`agent/main.go:437`). systemd restarts it every 5 seconds, but gives up after 5 starts within 60
seconds (`service/pf9-byohostagent.service`). The host then stays disconnected until someone starts
the agent by hand. This can also happen at boot, because `After=network.target` doesn't wait for a
working network.

- **Reproduced:** the agent exited in under 20 ms on a refused connection and on a failed DNS lookup.
  A test unit with the same limits was given up on after 26 seconds.
- **Workaround:** on the host, run:

  ```bash
  sudo systemctl reset-failed pf9-byohost-agent
  sudo systemctl start pf9-byohost-agent
  ```

- **Fix:** retry registration inside the agent, and start the unit after `network-online.target`.
  Keep the start limits. The [self-upgrade ADR](proposals/agent-self-upgrade-adr.md) sets them on
  purpose, so that a broken agent stops restarting.

## 3. Heartbeats stop after a host's clock is set back

The agent compares the last heartbeat time with the host's clock
(`agent/reconciler/heartbeat.go:49`). If the clock is set back, the last heartbeat lies in the
future, and the agent sends no more until the clock passes it. After 2 minutes the manager marks the
healthy host as disconnected. Restarting the agent doesn't help, because the last heartbeat time is
stored on the `ByoHost`.

- **Reproduced:** with the last heartbeat set 6 hours ahead, the agent skipped three heartbeats in a
  row.
- **Workaround:** clear the stored time, as a user in the `system:masters` group. In a test, the agent
  sent a heartbeat the next time it reconciled.

  ```bash
  kubectl patch byohost <name> -n <namespace> --subresource=status --type=merge \
    -p '{"status":{"lastHeartbeatTime":null}}'
  ```

- **Fix:** treat a last heartbeat in the future as due. This one-line change made heartbeats resume in
  the same test. Add a case for it to `TestHeartbeatDue`.

## 4. Disconnected hosts can be assigned to machines

`attachByoHost` takes the first free host and never checks its `AgentConnected` condition
(`controllers/infrastructure/byomachine_controller.go:698`). The machine then waits for an agent that
isn't running, even when healthy hosts are free.

- **Reproduced:** a host with `AgentConnected=False` was assigned without an error.
- **Workaround:** label the healthy hosts, and set a matching `spec.template.spec.selector` on the
  `ByoMachineTemplate`.
- **Fix:** skip hosts whose condition is `False`. Don't require `True`, because a host that just
  registered may not have the condition yet.

## 5. Hosts that skip installation are released without a reset

Cleanup runs `kubeadm reset` only when the `K8sComponentsInstallationSucceeded` condition is true
(`agent/reconciler/host_reconciler.go:502`). An agent started with `--skip-installation` never sets
that condition, so the host goes back to the pool with the old node still on it.

- **Reproduced:** without the flag, cleanup ran `kubeadm reset --force`. With it, cleanup ran no
  command and still released the host. Joining such a host to a new cluster was not tested.
- **Workaround:** run `sudo kubeadm reset --force` on the host before it is reused.
- **Fix:** decide by whether the node was bootstrapped (`K8sNodeBootstrapSucceeded`), not by whether
  the agent installed the components.

## 6. Older agent packages are not refused on Debian and Ubuntu

The [agent upgrade guide](agent-upgrade.md) says that installing an older version fails. On Debian
and Ubuntu it doesn't: the agent runs `dpkg -i`, which installs an older package with only a warning,
and nothing else compares versions. The package is also built without a version (`Makefile:563`), so
the published v2026.12.0 package calls itself `1.0`.

- **Reproduced:** `dpkg -i` with an older package exited with 0 and installed it. RPM was not tested.
- **Workaround:** compare `targetVersion` with `status.agentVersion` on each `ByoHost` before you
  create a `ByoHostAgentUpgrade`.
- **Fix:** compare versions in the agent, and set the real version on the package.
  `dpkg --refuse-downgrade` alone is not enough: it skips the older package but still exits with 0.

## 7. The install guide and release workflow still use VMware's project

- `clusterctl init --infrastructure byoh` (`docs/getting_started.md:52`) installs VMware's v0.5.0,
  because `clusterctl` has that address built in. The controller image it names can't be pulled.
- The agent download link in the same guide (line 143) returns 404. This fork's only release,
  v2026.12.0, has no files attached.
- The cluster templates in `test/e2e/data/infrastructure-provider-byoh` take their bundles from
  VMware's registry. Neither of the two bundles tried could be pulled.
- The release workflow writes VMware's image name into the release manifest
  (`.github/workflows/draft-release.yaml:23`).
- `metadata.yaml` ends at 0.5, so `clusterctl` rejects both v2026.12.0 and the planned v0.6.0 with
  "does not match any release series".
- `docs/release.md`, `docs/local_dev.md` (lines 120 and 328) and `docs/cluster_class.md` (lines 55 and
  133) still name VMware's repository or registry.

All of this was checked, using clusterctl v1.14.3 where it applies.

- **Workaround:** Platform9's Helm chart and its controller image are public. The chart is
  `oci://quay.io/platform9/cluster-api-provider-bringyourownhost/byoh-chart`, version `v2026.12.0`.
  It was downloaded and rendered, but not installed.
- **Fix, before v0.6.0 is released:**
  - Set the image in the workflow to
    `quay.io/platform9/cluster-api-provider-bringyourownhost/controller-manager`.
  - Add the new release series to `metadata.yaml`.
  - Point the templates at Platform9's bundles, such as
    `quay.io/platform9/byoh-bundle-ubuntu_24.04_x86-64_k8s`.
  - Correct the docs listed above.

## Host certificates are not renewed

Tracked in [#365](https://github.com/platform9/cluster-api-provider-bringyourownhost/issues/365).
Read from the code, not reproduced.

A host certificate lasts one year (`agent/main.go:147`), and nothing renews it. Setting
`CERTIFICATE_ROTATION=true` on the agent doesn't help:

- It reuses the bootstrap token, which expires after 30 minutes
  (`apis/infrastructure/v1beta1/bootstrapkubeconfig_webhook.go:39`).
- The running agent never loads the new certificate.

Reissuing a certificate by hand in the same cluster is blocked too. The approver refuses it while the
`BootstrapKubeconfig` that onboarded the host still exists
(`controllers/infrastructure/byoadmission_controller.go:596`), and nothing deletes that object
automatically.

Issue #365 proposes 30-day certificates. Renewal has to work before that change, or hosts lose access
after a month.

## Smaller issues

All of these were reproduced.

- **Uninstall leaves swap off.** It runs `swapon -a` before it restores the swap lines in
  `/etc/fstab`, so swap stays off until the next reboot. It also enables swap lines that an admin had
  commented out (`installer/internal/algo/ubuntu-templates/uninstall.sh.tmpl:46`).
- **`--downloadpath` has no effect.** The install script always uses `/var/lib/byoh/bundles`
  (`installer/internal/algo/common_ubuntu.go:57`), although the [agent guide](byoh_agent.md)
  documents the flag.
- **`owner: user:group` ignores the group.** Files written from the bootstrap data get the user's
  primary group instead (`agent/cloudinit/file_writer.go:112`).
- **Manager log lines keep growing.** Every Cluster event adds the same fields to a shared logger again
  (`controllers/infrastructure/byomachine_controller.go:411`).

## Security-related issues

- **Secrets in the agent log.** If the bootstrap script isn't valid YAML, the parse error contains the
  whole script, including any keys (`agent/cloudinit/cloudinit.go:69`). The agent writes that error to
  `/var/log/pf9/byoh/byoh-agent.log`, which every user on the host can read. In a test, a fake key
  appeared in the error. Fix: leave the script out of the error, and create the log with mode `0600`.
- **Unverified `imgpkg` download.** If `imgpkg` is missing on the host, the install script downloads it
  without a checksum and runs it as root. In a test, the first request went out over plain HTTP
  (`installer/internal/algo/ubuntu-templates/install.sh.tmpl:23`). Fix: use an `https://` address and
  check a pinned SHA-256, as the `Makefile` does for Helm.
