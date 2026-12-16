# mcp-tukit

An [MCP](https://modelcontextprotocol.io/) server for transactional
updates on immutable SUSE systems — openSUSE MicroOS, Leap Micro, SL
Micro, and SLES 16.1 in immutable mode — built on
[tukit](https://github.com/openSUSE/transactional-update), the library
and D-Bus service behind `transactional-update`.

It installs, removes and updates packages in new snapshots of the root
file system, shows the snapshots and whether a reboot is pending, rolls
back, and cleans up, the way `transactional-update` does. It is written
in Go and meant to run behind
[mcp-gateway](https://github.com/sdrahn/mcp-gateway), in the gateway's
sandbox with one capability and an SELinux domain of its own, with
SELinux enforcing.

## Status

The current release is **0.5.0** (2026-11-10), from the branch
`release-0.5`. `main` is 0.6 in development. Releases, with their source
tarballs and notes, are on the
[releases page](https://github.com/sdrahn/mcp-tukit/releases), and the
changes are in [CHANGELOG.md](CHANGELOG.md). Packages come from OBS
([packaging/suse](packaging/suse/README.md)).

| Version | Branch | mcp-gateway | The server runs |
|---|---|---|---|
| 0.5.x | `release-0.5` | 1.8.0 or later | as 0.4, hardened after a security review; `list_updates` takes `limit` |
| 0.4.x | `release-0.4` | 1.8.0 or later | as 0.3, and lists updates and refreshes the repositories |
| 0.3.x | `release-0.3` | 1.8.0 or later | in the gateway's sandbox with `CAP_SYS_ADMIN` only, and speaks MCP 2026-07-28 to it |
| 0.2.x | `release-0.2` | 1.8.0 or later | in the gateway's sandbox with `CAP_SYS_ADMIN` only (`sandbox.capabilities`) |
| 0.1.x | `release-0.1` | 1.7.0 or later | as a privileged server (`privileged: true`) |

How it is tested:

- **Unit tests** run against a fake tukitd and a fake systemd on a
  private D-Bus.
- **CI** builds the packages as OBS does in openSUSE Tumbleweed and Leap
  16.0 containers, with rpmlint and an installation test.
- **The functional tests** run in a MicroOS VM with SELinux enforcing
  and tukitd 6.1.3. They refresh the repositories and list the updates,
  install a package into a new snapshot, reboot
  with the server's own tool, apply a snapshot without a reboot, roll
  back and delete snapshots, and check that there are no SELinux
  denials.

Leap Micro, SL Micro and SLES 16.1 are not tested yet: the openQA
module for them is in `test/openqa`, not yet scheduled.

## Quick installation

This sets up mcp-tukit behind mcp-gateway on openSUSE MicroOS (or another
transactional system. Commands that need root rights start with `sudo`; run
everything else, in particular the test in step 4, as the ordinary user who
is to use the server (not as root: the role bindings below are for that
user, and root has none).

Install the **packages from OBS**; do not copy files from a source tree
onto the machine. mcp-tukit is more than one binary: it comes with an
SELinux module, a gateway profile with roles, the units for `apply` and
`reboot`, and a dependency on `tukitd`, and the packages install all of
that consistently and with the right labels.

Prerequisites:

- **A transactional system**: MicroOS, Leap Micro, SL Micro, or SLES 16.1
  in immutable mode. A regular Leap or SLES has no `tukitd` and no
  transactional snapshots, so the server is of no use there (development
  and the unit tests are fine).
- **mcp-gateway 1.8.0 or later** (0.2 through 0.5; see the table under
  [Status](#status)).
- **SELinux enforcing**, the tested configuration.
- **A release**: 0.5.0 (branch `release-0.5`) is the stable one; `main` is
  0.6 in development. Only MicroOS is covered by the functional tests
  (see [Status](#status)).

### 1. Packages

| Package | Purpose |
|---|---|
| `mcp-gateway` (1.8.0 or later) | the gateway: daemon, `mcp-connect`, policy, units |
| `mcp-gateway-selinux` | SELinux policy of the gateway; pulled in by `mcp-server-tukit-selinux` |
| `mcp-server-tukit-gateway` | the gateway profile and role definitions for mcp-tukit; pulls in `mcp-server-tukit`, `mcp-server-tukit-selinux` and `transactional-update` |
| `mcp-gateway-cockpit` | optional: the page of the web console where approvals are decided |
| `cockpit-ws` | optional, with `mcp-gateway-cockpit`: the web server of Cockpit (`cockpit.socket`); `mcp-gateway-cockpit` pulls in only `cockpit-bridge` |
| `cockpit-system` | optional, with `mcp-gateway-cockpit`: Cockpit's shell (menu and frame) that shows the pages; without it the browser says "Not found" after the login |

The packages are built in OBS: add the repository of the project that builds
them, then install everything in **one** transaction and
reboot. An SELinux module installed in a transaction takes effect at the next
boot, and a program installed before its module keeps the wrong label.

Add the repository and install the packages in the same transaction (on
openSUSE MicroOS, which follows Tumbleweed; the repository's key is
imported on first use):

```bash
sudo transactional-update run sh -c '
  zypper addrepo --refresh \
    https://download.opensuse.org/repositories/home:/sdrahn:/testing/openSUSE_Tumbleweed/ \
    mcp-testing &&
  zypper --gpg-auto-import-keys refresh mcp-testing &&
  zypper --non-interactive install mcp-gateway mcp-server-tukit-gateway mcp-gateway-cockpit cockpit-ws cockpit-system'
sudo reboot
```

After the reboot, `zypper lr -u` lists the repository. The repository is
a testing one (`home:sdrahn:testing`), and its URL is **only temporary**:
it will change when the packages move to a permanent OBS project.

### 2. Enable the server in the gateway

The gateway accepts a server with a capability (mcp-tukit holds
`CAP_SYS_ADMIN`, which tukitd requires) only from the administrator's
directory, so the package does not enable it. Link the profile there (for
more information see the mcp-gateway user guide, chapter 4, "Servers with a
capability"):

```bash
sudo ln -s /usr/share/mcp-gateway/profiles/tukit.yaml /etc/mcp-gateway/servers.d/tukit.yaml
```

### 3. Configure the gateway

```bash
# Who may connect to the gateway: members of the group mcp-users
sudo usermod -aG mcp-users <user>

# Who may do what: bind the user (or a group) to a tukit role.
# /etc/mcp-gateway/policy/rbac/data.yaml replaces the shipped default as a
# whole, so start from a copy and add the binding under `bindings:`
sudo mkdir -p /etc/mcp-gateway/policy/rbac
sudo cp /usr/share/mcp-gateway/rbac/data.yaml /etc/mcp-gateway/policy/rbac/data.yaml
sudo vi /etc/mcp-gateway/policy/rbac/data.yaml
```

```yaml
bindings:
  users:
    <user>: [tukit-operator]    # or tukit-reader: read-only
```

Replace `<user>` by the user's login name, without the angle brackets.

- `tukit-reader` may call `get_status`, `list_snapshots` and `list_updates`.
- `tukit-operator` may do that and `refresh_repositories`; every change
  waits for an approval, and `rollback`, `apply`, `reboot` and
  `run_in_snapshot` need one each time. Who may approve is set under
  `approvers:` in the same file (see [Who may do what](#who-may-do-what)).

Start with `tukit-reader` and check the read-only tools; switch to
`tukit-operator` when they work.

Then start the gateway and check the setup:

```bash
sudo systemctl enable --now mcp-gateway.service
sudo mcp-gateway --check       # validates the server definitions and the role data
sudo mcp-gateway-admin doctor  # types, labels, services
busctl --system list --activatable | grep tukit   # tukitd must be activatable on the bus
```

`tukitd` is started by D-Bus on demand and exits when idle, so
`systemctl status tukitd` shows `inactive (dead)` until the first call;
that is normal.

`mcp-gateway --check` warns about the capability of the server `tukit`; that
is expected. After a reboot into a new snapshot, `mcp-gateway-admin doctor`
also reports a program with the wrong SELinux label and how to fix it.

### 4. Try it with the command line

Log in again as the user from step 3 (the group `mcp-users` takes effect
then; `id -nG` must list it) and test the connection as that user, not as
root:

```bash
( printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"test","version":"0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  sleep 2
  printf '%s\n' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_status","arguments":{}}}'
  sleep 20 ) | mcp-connect --server tukit
```

`mcp-connect --server tukit` alone looks as if it hangs: it speaks MCP on
its standard input and output and waits for a client's messages. The test
above sends them and keeps the input open for 20 seconds (a closed input
ends the session before the server has started). The answers are the
server's `initialize` reply, the tools of the user's role and the result of
`get_status`, for example `Running snapshot 2; snapshot 3 is the default: a
reboot activates it.` That also starts `tukitd`.

If `tools/list` is empty or `get_status` answers `mcp-gateway: no matching
permission`, the user holds no role for `tukit`: the binding in step 3 names
another user, or the test ran as another user (the journal of the gateway
shows `sub=<user>` for each session; see `sudo journalctl -u mcp-gateway -b`).

To use the server with an agent, and to decide on approvals (the role
`tukit-operator` needs one for every change). `<gateway_host>` below is the
host that runs the gateway, the machine installed in steps 1 to 3 (its name
or address):

1. Enable the web console once, where approvals are decided (it needs
   `cockpit-ws` and `cockpit-system`, installed in step 1; on a transactional system a package
   installed later needs another transaction and a reboot):

   ```bash
   sudo systemctl enable --now cockpit.socket
   # only if firewalld is installed and running (systemctl is-active firewalld)
   # and the console is reached from another host:
   sudo firewall-cmd --permanent --add-service=cockpit && sudo firewall-cmd --reload
   ```

2. Ask for the installation of a package directly, as the user from step 3
   (not as root), with a call that stands in for an MCP client. Replace
   `package_name` by the package to install:

   ```bash
   PKG=package_name
   ( printf '%s\n' \
     '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"test","version":"0"}}}' \
     '{"jsonrpc":"2.0","method":"notifications/initialized"}'
     sleep 2
     printf '%s\n' '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"pkg_install","arguments":{"packages":["'"$PKG"'"]}}}'
     sleep 300 ) | mcp-connect --server tukit
   ```

   The call waits for an approval and prints nothing more until it is
   decided. Leave it running and go on in a browser (a request that is not
   decided within the `approval_timeout`, 2 minutes by default, ends
   without the change: open the page of the next item first, if you need the time).
3. Open `https://<gateway_host>:9090` in a browser, log in, and decide on the
   request in the section "MCP Gateway" (tab "Approvals"). Without a
   browser, in a second terminal as the same user:
   `mcp-gateway-admin approvals watch`, then
   `mcp-gateway-admin approvals approve <ID>`.
4. After the approval, the change is made in a new snapshot, and the
   answer of the call (`"isError":false`) appears in the terminal of
   item 2. The running system stays as it is until the snapshot is
   activated.
5. Activate the snapshot with a reboot (`sudo reboot`), or let an agent
   call the tool `reboot` (or, without a reboot, `apply`); each of them
   needs an approval of its own, decided as in item 3. `get_status` shows
   `reboot_pending` as long as the new snapshot is not active.

For an agent such as Claude Code that does the same on its own, see
[5. Try it with Claude Code](#5-try-it-with-claude-code).

### 5. Try it with Claude Code

[Claude Code](https://claude.com/claude-code) is an MCP client: it starts
`mcp-connect --server tukit` itself and speaks MCP with it, so the command
is not run by hand (alone, it only waits for a client's messages). This
shows how an agent installs a package through the gateway. Run Claude Code
on the machine, as the user bound to the role `tukit-operator` in step 3
(not as root).

1. Register the server once, for this user:

   ```bash
   claude mcp add --scope user tukit -- mcp-connect --server tukit
   claude mcp list
   ```

   `claude mcp list` shows `tukit` and whether it is connected; inside
   Claude Code the command `/mcp` shows the same. Claude Code names the
   server's tools `mcp__tukit__<tool>`, for example `mcp__tukit__pkg_install`.
2. Prepare the approval: open `https://<gateway_host>:9090`, section "MCP
   Gateway", tab "Approvals" in a browser (item 1 of step 4 enables the
   console), or run `mcp-gateway-admin approvals watch` in a
   second terminal.
3. Start Claude Code and ask for the installation, for example:

   ```
   Install the package <package_name> with the tukit server.
   ```

   Claude Code asks first whether it may use the tool
   `mcp__tukit__pkg_install` (its own permission, independent of the
   gateway). Allow it for this call.
4. The gateway holds the call until an approval is decided: Claude Code
   shows the tool as running. Decide in Cockpit (look at the package in the
   arguments first) or with `mcp-gateway-admin approvals approve <ID>`
   within the `approval_timeout`, 2 minutes by default.
5. After the approval, the package is installed in a new snapshot and Claude
   Code reports the result. Ask for `get_status`: `reboot_pending` is
   `true`, and the new snapshot takes effect at the next boot.
6. Activate it. Ask Claude Code to reboot, which needs an approval of its
   own (decided as in item 4), or reboot yourself with `sudo reboot`.

The two permissions are separate on purpose: Claude Code's question is the
agent's own, the gateway's approval is decided by a person the policy names,
and an agent cannot see or influence it. A user with the role
`tukit-reader` sees only the reading tools and cannot install anything.

**Claude Code on another machine.** Claude Code need not run on the test
machine: it can start `mcp-connect` there through SSH (mcp-gateway user
guide, chapter 5, "From another machine, over SSH"). `ssh` carries the
standard input and output, and the gateway sees the account SSH logs in
as, like a local user, so that account needs the role from step 3. Nothing
but SSH is needed.

1. On the machine with Claude Code (not on the test machine), set up a key
   that logs in without a question (the agent cannot answer a password
   prompt), and log in once by hand so that the host key is known.
   `<user>` is the user with the role from step 3 and `<gateway_host>` the
   machine that runs the gateway (the test machine). If the machine has no key yet,
   create one first with `ssh-keygen -t ed25519`:

   ```bash
   ssh-copy-id <user>@<gateway_host>
   ssh -o BatchMode=yes <user>@<gateway_host> mcp-connect --version
   ```

   The second command must print a version without asking anything.
2. Register the server with `ssh` instead of `mcp-connect`, with the full
   path of `ssh` (here `/usr/bin/ssh`) and `-T` (no terminal, so that only
   MCP passes):

   ```bash
   claude mcp add --scope user tukit -- /usr/bin/ssh -T -o BatchMode=yes <user>@<gateway_host> mcp-connect --server tukit
   claude mcp list
   ```
3. On the machine with Claude Code, start it and ask for the installation
   of a package, as in the first list above (for example "Install the package
   `<package_name>` with the tukit server"). Claude Code asks first whether it
   may use `mcp__tukit__pkg_install`; allow it. The call now waits for an
   approval of the gateway.
4. On the gateway host, decide on it before the `approval_timeout` (2 minutes
   by default) ends: in Cockpit at `https://<gateway_host>:9090` (section
   "MCP Gateway", tab "Approvals"), or in a terminal there with
   `mcp-gateway-admin approvals watch` and `approve <ID>`. The agent cannot
   decide on it, and the approval is not asked on the machine with Claude
   Code.
5. Claude Code reports the result after the approval. As in the first
   list above, `get_status` shows `reboot_pending`, and the new snapshot takes
   effect at the next boot (reboot on the gateway host).

Every connection is one SSH session: closing Claude Code ends it, and the
gateway ends the MCP session with it.

See [Behind mcp-gateway](#behind-mcp-gateway) for the details of the
profile, the roles and SELinux.

## Testing from Source Tree

To test `main` or another branch, build the packages from the source tree
(`packaging/suse/mcp-server-tukit.spec`, with `osc build` or in a home
project on OBS; see [packaging/suse](packaging/suse/README.md)) instead of
distributing files by hand. The installation then stays the same as in
[Quick installation](#quick-installation), and the SELinux labels are right.

## How it works

```
agent ──MCP──▶ mcp-connect --server tukit
                  │ 1. opens /run/mcp-gateway/mcp.sock
                  │ 2. sends mcp-gateway/hello {"server":"tukit"}
                  ▼
               mcp-gateway (policy, approvals)
                  │ 3. identifies the user through the kernel (uid, SELinux)
                  │ 4. looks up "tukit" in servers.d, checks the policy
                  │ 5. starts mcp-server-tukit in the sandbox (systemd unit)
                  ▼ MCP over stdio
               mcp-server-tukit ──D-Bus──▶ tukitd
               mcpsrv_tukit_t              unconfined_service_t
               root, CAP_SYS_ADMIN only    (root)
                                           │ zypper, chrooted
                                           ▼
                                           snapshot
```

The arrows are different connections:

- **MCP** (Model Context Protocol) says *what* is spoken: JSON-RPC 2.0
  messages such as `tools/list` and `tools/call`. **stdio** says *how* it
  is carried: the standard input and output of a process, one JSON message
  per line. "MCP over stdio" is the protocol over that carrier; MCP also
  runs over HTTP.
- **agent to `mcp-connect`:** the agent (the MCP client, for example Claude
  Code) starts `mcp-connect --server tukit` as a child process and speaks
  MCP with it over its stdin and stdout.
- **`mcp-connect` to `mcp-gateway`:** over the gateway's Unix socket
  `/run/mcp-gateway/mcp.sock`, with the same lines of JSON-RPC.
  `mcp-connect` first sends the notification `mcp-gateway/hello` with the
  server's name (the protocol itself names no server: the connection does),
  and then only copies bytes in both directions. The gateway takes the
  user from the kernel (the socket's peer credentials), not from anything
  the client sends.
- **`mcp-gateway` to `mcp-server-tukit`:** also MCP over stdio, but not a
  plain pipe. The gateway is an MCP proxy that ends the client's session,
  decides on every message (policy, approvals) and opens its own MCP
  session to the server. It starts the server on the first call as a
  transient systemd service in the sandbox, with its stdin and stdout on
  one end of a socket pair that the gateway holds.
- **`mcp-server-tukit` to `tukitd`:** not MCP: D-Bus calls on the system
  bus. `tukitd` makes the snapshot.

The server does **none of the privileged work itself**. Every tool is a
call to tukitd (`org.opensuse.tukit` on the system bus), which creates
the snapshot, mounts it, runs zypper in it and makes it the next
default. The server process needs no mounts, no btrfs ioctls, no files
and no network: its SELinux domain allows the gateway's backend
baseline, the D-Bus chat with tukitd, and starting the reboot and apply
units, and nothing else.

The instance holds **one capability**, `CAP_SYS_ADMIN`, and runs as
root, in the gateway's sandbox otherwise (`sandbox.capabilities`, from
mcp-gateway 1.8): a read-only system, no home directories, no network,
the gateway's system call filter, `no_new_privs`, its MCS pair. tukitd
registers its D-Bus methods without `SD_BUS_VTABLE_UNPRIVILEGED`, so
sd-bus answers only callers holding `CAP_SYS_ADMIN`, whatever the bus
policy says; and tukitd's bus policy lets in root only. The capability
is what tukitd checks; the server never uses it, and its SELinux domain
does not allow it to. Landlock keeps the instance from writing anywhere
as a second wall.

A change goes as `transactional-update` does it:

1. `Open` a new snapshot from the base (by default the **default**
   snapshot, so changes made before a reboot add up — like
   `transactional-update --continue`; `active` starts from the running
   system and discards changes not yet booted).
2. `Call` zypper in it, chrooted, and wait for tukitd's
   `CommandExecuted` / `Error` signal.
3. `Close` it (it becomes the default, active at the next reboot) if
   zypper succeeded — exit codes 0, 102, 103, 106, as
   `transactional-update` accepts them — or `Abort` it if zypper failed
   or had "Nothing to do.", so no empty or broken snapshot is left.

A change is finished even when the client cancels the call or its
connection breaks (the gateway's guidance for servers that change the
system): the snapshot is closed or discarded once zypper ends, within
`-timeout` (2 h). While a change runs, the server sends progress
notifications when the client asked for them. Changes of one instance
are serialized.

The command line passed to tukitd is built from validated arguments
only, every word single-quoted: tukitd splits it with `wordexp(3)`
without `WRDE_NOCMD`, so an unquoted `$(…)` would run as root. Package
arguments must look like package names (`vim`, `vim.x86_64`,
`pattern:base`, `kernel-default>=6.4`); paths, URLs, options and
anything with spaces or shell characters are refused.

## Tools

| Tool | Changes | What |
|---|---|---|
| `get_status` | no | active snapshot, default snapshot, whether a reboot is pending |
| `list_snapshots` | no | snapshots with number, date, description, active/default |
| `list_updates` | no | the package updates (`zypper list-updates`) or needed patches (`zypper list-patches`, with category and severity) the repositories offer, as the system would be from `base`; at most `limit` of them (500 unless given, up to 5000), `count` tells how many there are |
| `refresh_repositories` | repository cache only | `zypper refresh` (`force`) |
| `pkg_install` | yes | `zypper install` in a new snapshot (`accept_licenses`, `no_recommends`) |
| `pkg_remove` | yes | `zypper remove` in a new snapshot (`clean_deps`) |
| `update_system` | yes | `zypper update` / `dist-upgrade` / `patch` in a new snapshot |
| `rollback` | yes | make a snapshot the default (next boot) |
| `delete_snapshot` | yes | delete a snapshot (never the active or the default one) |
| `cleanup_snapshots` | yes | tukit cleanup |
| `apply` | yes | make the default snapshot's `/usr`, `/etc` and `/boot` the running system's without a reboot, as `transactional-update apply` does (`snapshot`: the one you expect to apply) |
| `reboot` | yes | reboot into the default snapshot, as `transactional-update reboot` does (`snapshot`: the one you expect to boot; `force`) |
| `run_in_snapshot` | yes | any command as root in a new snapshot — **only with `-allow-commands`** |

Changing tools carry `destructiveHint`, reading ones `readOnlyHint`;
results have `structuredContent` with an `outputSchema`.

### Rebooting

A change takes effect at the next boot. `reboot` is a tool of its own,
with an approval of its own for every call (role `tukit-operator`, scope
`once`), so that installing and rebooting are two decisions:

- It refuses when no reboot is pending (the default snapshot is the
  running one) unless `force` is set, when `snapshot` is given and is
  not the default (the agent names what it expects to boot, so a change
  made meanwhile by someone else is not booted unseen), and while a
  change of the same instance is running.
- tukitd has no reboot of its own, and the server stays unprivileged:
  it asks systemd to start one unit, `mcp-tukit-reboot.service`, which
  runs `transactional-update reboot`. So the administrator's
  `REBOOT_METHOD` applies: `systemd` (soft-reboot or kexec where
  `tukit.conf` allows them), rebootmgr's maintenance window (`auto` when
  rebootmgr runs), `kured`, `notify`, `none`. The result names the
  method.
- The unit waits 10 s before it reboots, so that the answer reaches the
  agent; the agent's connection ends with the reboot.
- The server may start this unit and nothing else: SELinux allows the
  domain `service start` on the type `mcpsrv_tukit_unit_t` only, which
  only this unit file has. (systemd lets a caller with `CAP_SYS_ADMIN`
  start units without asking polkit.)
- `-reboot-unit ""` turns the tool off.

### Applying without a reboot

`apply` is the other way to make a change live: it runs
`transactional-update apply`, which mounts the default snapshot's
`/usr`, `/etc` and `/boot` into the running system, so that newly
installed programs can be used at once. It needs an approval of its own
for every call, like `reboot`.

- As with an update on a system without snapshots, running programs
  keep the files they have open and services are not restarted; a new
  kernel or initrd takes effect only at the next reboot. The tool's
  description and result say so.
- It refuses when there is nothing to apply (the default snapshot is
  the running one), when `snapshot` is given and is not the default,
  and while a change of the same instance is running.
- The same way as for `reboot`, the server starts one unit,
  `mcp-tukit-apply.service`; unlike `reboot`, it waits for the unit's
  end and reports whether `transactional-update apply` succeeded (the
  details are in `journalctl -u mcp-tukit-apply.service`). SELinux lets
  the domain start this unit (its own type,
  `mcpsrv_tukit_apply_unit_t`) and the reboot unit, no other.
- `-apply-unit ""` turns the tool off.

Options: `-base` (default base snapshot), `-timeout`, `-zypper` (path
in the snapshot), `-allow-commands`, `-reboot-unit`, `-apply-unit`, `-instructions`
(text that opens the server's instructions), `-check` (connect to tukitd and list the
snapshots), `-version`.

## Behind mcp-gateway

`dist/` holds what a package installs for the gateway (the package
`mcp-server-tukit-gateway` in `packaging/suse/mcp-server-tukit.spec`):

| File | Installed as |
|---|---|
| `dist/gateway/tukit.yaml` | `/usr/share/mcp-gateway/profiles/tukit.yaml` — server `tukit`, `run_as: root`, `sandbox.capabilities: [CAP_SYS_ADMIN]`, `selinux_type: mcpsrv_tukit_t`, no network, no home directories, Landlock (system read-only, no writes); takes effect once linked into `/etc/mcp-gateway/servers.d` (below) |
| `dist/gateway/roles.yaml` | `/usr/share/mcp-gateway/policy/mcp/profiles/tukit/data.yaml` — roles `tukit-reader` and `tukit-operator` |
| `dist/systemd/mcp-tukit-reboot.service` | `/usr/lib/systemd/system/mcp-tukit-reboot.service` — the reboot (`transactional-update reboot`) |
| `dist/systemd/mcp-tukit-apply.service` | `/usr/lib/systemd/system/mcp-tukit-apply.service` — the apply (`transactional-update apply`) |
| `dist/selinux/mcp_tukit.{te,fc}` | module `mcp_tukit` (package `mcp-server-tukit-selinux`) |

The gateway accepts servers with capabilities, as privileged ones, only
from the administrator's directory, so installing the package never
creates one. Enable it by linking the definition there:

```bash
sudo ln -s /usr/share/mcp-gateway/profiles/tukit.yaml /etc/mcp-gateway/servers.d/tukit.yaml
sudo systemctl reload mcp-gateway.service
```

### Who may do what

The three layers of the gateway's chapter 13 apply:

- **The gateway's policy** decides who may call which tool:
  `tukit-reader` gets `get_status`, `list_snapshots` and
  `list_updates`; `tukit-operator` gets those,
  `refresh_repositories` without approval (it changes only zypper's
  repository cache), and every change **with approval**
  (out-of-band, in Cockpit); `rollback`, `apply`, `reboot` and
  `run_in_snapshot` need an approval of their own each time (scope
  `once`).
- **tukitd** answers callers with `CAP_SYS_ADMIN` only, and does the
  work as root. The gateway's instance is the only such caller it gets
  through MCP; whoever can call it can run commands as root in new
  snapshots, so the gateway's roles and approvals are what guard that.
  The gateway treats a server with capabilities as a privileged one
  here: its calls are allowed without approval only by permissions
  naming server and tool without wildcards, and every decision on it
  goes to the kernel audit log.
- **SELinux** keeps the instance to the D-Bus chat with tukitd and
  starting the reboot and apply units, and does not let it use
  `CAP_SYS_ADMIN` in the kernel.

Bind users or groups to the roles in the gateway's role data:

```yaml
bindings:
  groups:
    sysops: [tukit-operator, systemd-reader]
```

### SELinux

`mcp_tukit.te` uses the gateway's `mcp_gateway_backend_template(tukit)`
(from `mcp-gateway-selinux`) and adds `dbus_system_bus_client` and
`dbus send_msg` both ways between `mcpsrv_tukit_t` and tukitd's domain;
for the reboot and apply tools, the D-Bus chat with systemd and
`service start`/`status` on `mcpsrv_tukit_unit_t` and
`mcpsrv_tukit_apply_unit_t`, the two units' own types, only.
openSUSE's policy has no module for tukitd (`/usr/sbin/tukitd` is
`bin_t`), so systemd runs it as `unconfined_service_t`; a block for a
future `tukitd_t` is included. The instance runs with its own MCS
category pair, like every gateway instance.

On a transactional system, install the server, its SELinux module and
the gateway's in one transaction, then reboot: a module installed in a
transaction takes effect at the next boot, and a program installed
before its module keeps the wrong label (gateway user guide, chapter 2,
"Transactional systems"). `mcp-gateway-admin doctor` checks types and
labels.

```bash
sudo transactional-update pkg install mcp-gateway mcp-server-tukit-gateway
sudo reboot
```

## Building

```bash
make check      # gofmt, go vet, go test -race (the tukit client tests need dbus-daemon)
make build      # bin/mcp-server-tukit
make selinux GATEWAY_IF=../mcp-gateway/selinux/mcp_gateway.if   # dist/selinux/mcp_tukit.pp
make install install-selinux DESTDIR=...
make build-tests install-tests DESTDIR=...   # the functional tests, as packaged
```

## Packaging and tests

| Path | What |
|---|---|
| `packaging/suse/` | the OBS package: spec, `_service`, rpmlintrc and how to set it up ([README](packaging/suse/README.md)); packages `mcp-server-tukit`, `-gateway`, `-selinux`, `-tests` |
| `test/vm/run-tests.sh` | the functional tests on a real transactional system with SELinux enforcing: phase 1, the reboot phase (the tool's own reboot), phase 2 (package `mcp-server-tukit-tests`) |
| `test/tukitcall/` | their client: one MCP request through the gateway's `mcp-connect` |
| `test/vm/run-vm.sh`, `prepare.sh` | CI: a MicroOS VM provisioned by Combustion, the packages installed with `transactional-update`, the phases with the tool's reboot between them |
| `test/openqa/` | the openQA test module and the plan for openQA ([README](test/openqa/README.md)) |

CI (`.github/workflows/ci.yml`): Go tests and lint; the SELinux module
against the reference policy; mcp-gateway's packages built from its
source; this package built as OBS builds it in Tumbleweed and Leap 16
containers, with rpmlint and an installation test; then the VM tests.

Requirements: Go ≥ 1.24; for the module the reference-policy devel files
(`selinux-policy-devel` on openSUSE/SLES) and the gateway's interface
(installed by `mcp-gateway-selinux`, or `GATEWAY_IF`).

The only dependency is [godbus](https://github.com/godbus/dbus) (the
gateway uses it too). The MCP protocol core (`internal/mcp`) follows the
gateway's own servers' (newline-delimited JSON-RPC on stdio,
cancellation, progress). It speaks MCP 2026-07-28: `server/discover`
instead of the `initialize` handshake, the protocol version in each
request's `_meta`, `resultType` in results, and a request naming a
version it does not speak refused with `-32022`. It keeps no state per
connection. Earlier clients are served as before, with `initialize`
and protocol versions 2025-11-25 down to 2024-11-05. mcp-gateway 1.8
probes with `server/discover` and so uses the server without the
handshake.

## Not yet

- The functional tests in openQA on Leap Micro, SL Micro 6.x and SLES
  16.1 (immutable); and a profiling run (`mcp-gateway-admin profile`)
  to confirm the domain needs nothing more.
- tukitd before 6.0 has no `…WithOpts` methods: the server falls back to
  `Open` and the snapshot gets no description.
- What `transactional-update` does beyond tukit is not done: bootloader
  and initrd handling outside package scriptlets, `apply-oci`, `kdump`,
  `register`, `migration`, `setup-selinux`.
- Changes to `/etc` overlays are handled by tukit; files below `/etc`,
  `/var` and `/home` are not this server's business (they are writable
  on the running system).
- No capability at all: that needs tukitd to mark its methods
  `SD_BUS_VTABLE_UNPRIVILEGED` upstream and leave access to its bus
  policy (and polkit).
- Possibly moving `dist/gateway` into mcp-gateway's `profiles/` as
  `mcp-gateway-profile-tukit`, like the other system management servers.

## License

MIT; see [LICENSE](LICENSE).
