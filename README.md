# Mac remote access and direct deployments

A deployment brief for a personal Apple silicon Mac, an authorized Windows viewer and local coding assistants. The Mac runs the tools. Office setup is a manual checklist. This repository contains instructions only.

**Keep private data local.** No server inventory, addresses, project names, credentials, device IDs, connection links, logs, screenshots or generated machine settings belong in this repository. Do not write to this repository during setup.

## How to use this brief

Give a local coding assistant the intended GitHub revision and ask it to implement the Mac sections on the actual home Mac. Use a clean workspace outside product repositories. Treat files from the internet as reference material. Review changes before using a newer revision. Do not execute code from a remote URL.

- [Mac implementation](#mac-implementation)
- [Deployment routing](#deployment-routing)
- [Remote desktop](#remote-desktop)
- [Power and recovery](#power-and-recovery)
- [Acceptance tests](#acceptance-tests)
- [Manual Windows checklist](#manual-windows-checklist)

## Mac implementation

Implement the following on the owner's Mac. Communicate in Persian. Complete the safe, applicable steps and tests. Do not stop at a plan. If running in a cloud shell, VM, Windows, WSL or on a different device, do not install or change anything there. Windows is entirely manual. Do not install an agent or run administrative tasks on the office PC.

**Desired behavior**

| Workload originating on the Mac | VPN up | VPN interrupted, off or reconnecting |
| --- | --- | --- |
| Claude provider connections, including protected helpers | Approved VPN only | Blocked until the protected route is verified |
| Codex provider connections | Preserve the intended VPN-only path | No direct fallback for provider traffic |
| SSH, SCP, SFTP and rsync over SSH to the owner's approved deployment targets | Ordinary ISP path, including when a coding tool starts the operation | Direct path remains usable while the WAN is up |
| Git over SSH to those same targets | Direct, including nonstandard SSH ports | Direct while the WAN is up |
| Jump Desktop Connect and ordinary applications | Ordinary ISP path | Ordinary ISP path while the WAN is up |

A model cannot receive new cloud instructions during loss of its protected connection. A local transfer already running should be able to continue where the client lifecycle permits. A direct transport cannot keep a cloud task alive or survive an actual Internet outage by itself.

### Baseline and safety

1. Confirm the local Mac, macOS build, installed X-VPN version, application identities, coding client types, network mode, power state, login state and existing remote setup. Distinguish the CLI, desktop app, IDE, background helpers, local command runner, remote shell and cloud sandbox. The Mac can only control traffic that originates there.
2. Locate the owner's existing protective launcher or equivalent guard using owner-provided local context. Inspect its actual scope read-only. Determine whether it protects by process, application identity, user, group, interface or policy. Verify that running protected clients and helpers use the intended launch path. Check for overlapping policies affecting child tools. Do not rely on fixed IDs, interfaces or a single status indicator. Do not display secrets, command arguments, full environments or configuration dumps.
3. Record the original nonsecret settings, changes, tests and rollback instructions in an owner-only folder outside all product repos. Maintain a local checkpoint before each networking change. Keep existing projects, SSH identities, trust settings, remote servers, background jobs and other users untouched. No forced reboot, logout, VPN cycling during active work, or service restarts that interrupt the owner.
4. Preserve FileVault, normal authentication, account MFA, host key checks, sandbox and OS security. Do not disable or weaken an existing guard, alter its packet-filter rules, use blanket allow rules, or rely on a global emergency kill switch that takes down all ordinary traffic. Never suppress security or privacy prompts. The owner performs authentication and elevation directly in trusted system or vendor UI. Never request passwords, private keys, recovery codes, tokens or access links in chat.
5. Apply networking changes with the owner at the Mac or a verified independent recovery path. Never disconnect your own only control channel. Prepare an offline test procedure if the coding assistant itself depends on the VPN. Group necessary owner actions. Continue independent work when a step is blocked. Restore only your own changes to the previously verified safe state if a regression occurs.

## Deployment routing

### Separate service traffic from tool traffic

The required distinction is between provider communications and legitimate deployment operations, even when both originate from the same user interface. An ordinary Terminal test alone cannot establish that an assistant's tools follow the correct route.

1. Reuse an existing correct policy. Inspect **X-VPN → Smart Routing → Split Tunneling → Via VPN** in the installed build. Prefer the narrowest supported rule for the protected vendor services and their dedicated executables. Ordinary software and authorized deployment tools should retain the ISP path. Do not add a whole shell, shared runtime, browser, terminal, user account, deployment helper or remote host to the AI tunnel. Avoid a rule that sends everything except one app through the VPN.
2. Check the interaction among the existing launcher, VPN app rules, kill switch, network extensions, DNS and actual tool identities. System-wide kill switches can prevent direct deployment and remote access. App-only selection can include child processes. An X-VPN checkbox, a shell alias, removing proxy variables, a default route or binding an interface cannot alone establish separation. Do not rely on the same host's main routing table to identify every per-app flow.
3. Keep all required provider authentication, API, streaming and helper traffic protected, including during startup, egress changes, DNS changes and IPv6 availability. Do not guess provider IP ranges from snapshots, allow all traffic to shared CDN addresses or trust a partial domain list. Require a verified supported separation. If settings conflict, preserve the stronger protection and mark the failing boundary explicitly. Never test a possible leak with a real unprotected provider request.
4. The default route for ordinary user traffic is direct. This covers present and future authorized Iranian deployment targets without a country IP database or individual VPN exceptions for every server. Preserve explicitly required private routes, bastions and existing approved exceptions for other targets. Do not assume a server is reachable directly just because its domain or IP looks local. Do not broaden authorization. No discovery, probing or connection to unknown servers.
5. Use existing locally authorized deployment aliases and configuration supplied by the owner. Scope review to relevant entries and known deployment workflows, with no private key reads, credential search or unauthorised transfers. Respect SSH host verification, explicit ports, remote users, normal authentication and required jump hosts. Never remove a required transport policy. Reuse the normal client and tools whenever their direct route can be verified. No reverse tunnels, inbound services, exposed ports, global SSH rewrites, agent forwarding or generic command proxies.
6. Have local Claude Code and Codex learn the verified deployment workflow through supported, private, user-level instructions or local deployment profiles. Preserve unrelated instructions. Avoid publishing a host list or editing product repositories. Include how each tool invokes an already authorized deployment, how to verify the direct path and how to add a new approved alias privately. Do not proxy all application networking or redirect all SSH blindly.
7. If a parent process policy captures child SSH, keep the parent protected. Consider an existing, separately authorized local deployment workflow whose own execution context uses the ordinary route. If needed, implement a narrowly scoped, owner-approved **local deployment task** for named targets and existing operations. Keep its configuration private, nonprivileged and restricted to fixed approved actions and artifact locations. Respect the caller's permissions, existing approvals and sandbox. No unrestricted shell service, arbitrary command relay, network listener, secret copies, elevation or mechanisms to defeat access controls. Validate target and artifact selections, reject unknowns, and default to dry-run. If an independent workflow requires new permissions or changes to the trust boundary, present the exact decision, leave it disabled and finish all unaffected steps.
8. Preserve existing SSH key handling, known-host checks and permissions. If a workflow uses an encrypted key, use its existing authorized identity mechanism. Never save a passphrase or weaken verification for unattended deployment. If a target is missing, provide a local setup entry point for the owner. New aliases should need no VPN rule edits. In the future an owner-approved deployment can use the normal workflow without a manual upload.

**Scope of this setup.** No real release, remote code execution for deployment, production mutation, changes to server-side access or use of new infrastructure. An existing approved staging target and a permitted harmless test are needed to prove remote data transfer. If unavailable, test locally with fixtures and leave the remote case visibly pending. Do not substitute any unrelated public service for an authorized target.

## Remote desktop

1. On the Mac use the stable signed **Jump Desktop Connect** host from the [official host installer](https://docs.jumpdesktop.com/connect/install/). Verify publisher and Gatekeeper assessment. Do not install the paid Mac viewer. If already installed, preserve ownership. Use one intended account with [two-factor authentication](https://docs.jumpdesktop.com/account/manage-account/) and [unattended access](https://docs.jumpdesktop.com/connect/unattended-access/). Review unexpected existing grants privately, without revoking them automatically. No public links, guest access or automatic OS login.
2. Request only required [macOS permissions](https://docs.jumpdesktop.com/connect/macos-permissions/). Verify Screen Recording, Accessibility and, on macOS 14+, Privacy & Security → Remote Desktop for this host. Check the last permission manually. Leave unrelated permissions off. Do not enable Apple Remote Management, Screen Sharing, Remote Login, router forwarding or DMZ.
3. Enable Fluid and **Start Jump Desktop when my computer starts**. On the personal Mac set **Settings → Network → Proxy Settings → Type → None → Apply** when compatible with the intended normal network. This setting only affects the application proxy. Verify actual service and media routes separately. Keep the work network configuration unchanged.
4. Confirm service health, account Online status and true remote keyboard and mouse control from a separate network. Preview on an approved personal device if available. A local process check cannot substitute for the Windows test. Check [network requirements](https://docs.jumpdesktop.com/deployment/network/requirements/) and [host recovery](https://docs.jumpdesktop.com/troubleshooting/computer-offline/) before considering intervention. No blind periodic restarts or additional unattended-access tool.
5. Aim for one readable display at about 1080p, Auto codec, frame rate and bandwidth, and High color for text. If needed test 30 fps and 8–12 Mbps. Measure using [Fluid statistics](https://docs.jumpdesktop.com/viewer/performance/connection-statistics/). A peer connection or relay can both use the ordinary ISP. A label such as Direct NAT does not prove independence from X-VPN.
6. If ordinary permitted networks cannot sustain Jump, document the measured blocker and assess a separately approved [RustDesk self-hosted option](https://rustdesk.com/docs/en/self-host/). No paid plans, purchases, server setup or second host without an explicit decision.

## Power and recovery

- Keep the laptop plugged in, ventilated, lid open and signed in with the screen locked. Allow the display to sleep. Enable [prevent automatic sleep on power adapter](https://support.apple.com/guide/mac-help/mchle41a6ccd/mac). Verify [automatic rejoin](https://support.apple.com/guide/mac-help/mh11935/mac) for trusted home Wi-Fi. Prefer wired Ethernet if available. Do not rely on a wake request from the Internet.
- Implement or reuse a visible, reversible, owner-controlled home mode. Arm it while at home on stable AC. Make it easy to disable before travel. Use a user-level power monitor with standard macOS facilities. Before a power outage, observe changes so the Mac can remain awake even if the router disappears. Avoid binding the mode to continuous Wi-Fi availability.
- At AC loss, prevent idle system sleep for up to **150 minutes** or until battery reaches **25%**, whichever comes first. These are adjustable starting values for a two-hour outage. Use an appropriate bounded IOKit idle-sleep assertion or a managed instance of the system caffeinate tool with the remaining time. Do not keep the display on or simulate user activity. Respect lid close, explicit sleep and OS protections. Stop only the helper's assertion on disarm, low battery, unknown unsafe state, timeout or return of AC. Avoid extending the budget on flaps, repeated events, relaunch or polls. Re-arm only after stable AC. Avoid infinite busy loops and global sleep changes.
- If necessary create a transparent per-user login item or LaunchAgent independent of Terminal and AI availability. No privileged watchdog or telemetry. Provide local status, enable, disable, uninstall and rollback actions. Test the state machine with fake power events and inspect actual assertions. Do not deplete the battery or force a reboot for testing.
- Record time from usable WAN to host online, then viewer recovery, then successful control. Native [reconnection](https://docs.jumpdesktop.com/troubleshooting/cant-connect/) covers brief interruptions. A long outage can require another click or authentication. Never store passwords or automate unlocking. A cold start may require FileVault unlock. Router, radio and ISP connectivity also have to recover.

## Acceptance tests

Keep a private local matrix. Use **PASS / FAIL / BLOCKED / UNTESTED** per row, endpoint and caller. Only mark an observed result as passed. Separate local simulation, configuration, real connectivity and full workflow proof.

| Test | Required observation |
| --- | --- |
| Provider protection | Existing guard's safe diagnostics or an equivalent benign test under the same policy confirm no direct provider traffic on startup, VPN loss and recovery. Check dedicated helpers, both available IP families and DNS. |
| Direct deployment | Compare a fresh authorized operation from Terminal, Claude Code and Codex separately, including the actual local tool runner, while the VPN is up. Confirm egress using process-specific network evidence and a permitted endpoint-side observation where available. Do not publish addresses. Distinguish a sandbox denial, denied authorization, required bastion, stale multiplexed connection, provider route, verified direct route and unverified route. Check the effective ProxyJump, ProxyCommand and connection-sharing behavior without printing sensitive values. A reused SSH connection is insufficient. |
| Transfer | For each transport actually in use, verify the existing workflow with a permitted non-production test artifact and checksum in an approved test location. Clean up only the test artifact. If that is not authorized, limit testing to local dry-run and mark the real transfer pending. |
| VPN transitions | In a safe maintenance window check three transitions, including an already running direct operation and a fresh direct operation while the VPN is unavailable. Use an offline local test for cloud callers that cannot receive new instructions. Distinguish synthetic evidence from a live tool run. Do not depend on remote model availability to recover. |
| Future hosts | A new local sample alias requires no new VPN rule. A restricted task must reject unknown targets or unsafe inputs. Do not connect to a made-up host. |
| Remote control | Test an active session and a new connection during VPN changes. Aim for zero VPN-related drops, working keyboard/mouse and no intervention at home. Record the real Windows test separately. |
| WAN and power | Short loss, 3–5 minutes, then an observed two-hour outage. Measure battery and time until host online, viewer display and input. Aim for host online within 120 seconds of actual Internet recovery. No hands-free viewer claim if a click or password was needed. |
| Everyday use | Observe 30–60 minutes of normal work. Record connection type, protocol, latency variation, packet loss and readability. Check idle lock and safe disconnect. |
| Rollback | Verify protection preserved, no unwanted remote access, no secrets in output, previous settings documented and a working disable path. |

Finish with a concise Persian report and private local paths to the test evidence, rollback procedure and reusable deployment instructions. Distinguish what was actually installed from what is verified. For each caller state whether authorized uploads can run directly and what is pending. End with the following manual Windows checklist in Persian. Do not configure Windows yourself.

## Manual Windows checklist

این بخش روی ویندوز شرکت کاملاً دستی است. فقط در صورت مجاز بودن استفاده از ریموت در شرکت انجام شود.

1. **قبل از حضور مسئول فناوری اطلاعات** مک را از شبکه‌ای دیگر امتحان کنید. در ویندوز ۱۰ یا جدیدترِ ۶۴ بیتی، [صفحهٔ رسمی دانلود](https://jumpdesktop.com/download.html) را باز کنید و فقط **Viewer for Windows** را انتخاب کنید. اگر استفاده از [نسخهٔ مرورگر](https://app.jumpdesktop.com/) مجاز است، از بخش My Computers می‌توانید بدون نصب هم تست کنید.
2. **در زمان حضور مسئول** از حساب معمولی خودتان نصب‌کنندهٔ پایدار را اجرا کنید. امضای ناشر را با مسئول بررسی کنید. اگر ویندوز درخواست دسترسی کرد، مسئول رمز را خودش وارد کند. میزبان Connect، ابزار خط فرمان، VPN دوم یا درایور اختیاری لازم نیست.
3. **قبل از رفتن مسئول** برنامه را ببندید و با حساب عادی باز کنید. در File → Settings → Updates نسخهٔ پایدار را بررسی کنید و بتا را خاموش بگذارید. از File → Sign In وارد حساب شخصی شوید. اگر اتصال برقرار نشد، مسئول [نیازمندی‌های خروجی شبکه](https://docs.jumpdesktop.com/deployment/network/requirements/) را مطابق سیاست شرکت بررسی کند. هیچ سرویس ورودی روی ویندوز لازم نیست.
4. **آزمون نهایی** مک را باز کنید، رمز را فقط در پنجرهٔ معتبر وارد کنید و ذخیره نکنید. تایپ و ماوس را آزمایش کنید. اتصال را قطع کنید، برنامه را کاملاً ببندید و دوباره بدون دسترسی ادمین وصل شوید. در صورت تمایل Privacy Mode را فعال و قفل شدن مک را بعد از قطع بررسی کنید. تعداد درخواست‌های دسترسی نصب و آپدیت‌های آینده قابل تضمین نیست.

## Technical references

- [X-VPN split tunneling on Mac](https://xvpn.io/resources/split-tunneling) and [kill switch behavior](https://xvpn.io/features/kill-switch)
- [Apple per-app mapping and spawned tools](https://developer.apple.com/documentation/devicemanagement/apptoapplayervpnmapping/applayervpnmappingitem) describes an OS feature. It does not establish how a given VPN build classifies traffic.
- [OpenSSH client configuration](https://man.openbsd.org/ssh_config) and [Claude Code network settings](https://code.claude.com/docs/en/network-config)
- [Jump proxy settings](https://docs.jumpdesktop.com/deployment/network/proxy/), [Windows viewer installation](https://docs.jumpdesktop.com/viewer/install/), [browser viewer](https://docs.jumpdesktop.com/viewer/browser/) and [privacy mode](https://docs.jumpdesktop.com/viewer/session/privacy-mode/)
