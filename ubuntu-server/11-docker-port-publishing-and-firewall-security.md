# 11 - Docker Port Publishing, Linux Processes, and Firewall Security

**Sessions:** November 20, 2026, and December 3, 2026 (terminal timestamps may be UTC)  
**Project:** HomeLab-Learning  
**Host:** Trigkey mini PC running Proxmox VE 9.2.26  
**VM:** 100, Ubuntu Server 26.04.1 LTS (\`ubuntu-server\`)  
**Ubuntu LAN IP:** \`192.168.1.22/24\`  
**Application:** Nginx in Docker (\`lab-web\`)  
**Status:** Port publishing, SSH access after enabling UFW, and Docker firewall inspection tested successfully

> **Scope:** This document records observed lab commands, results, explanations, and security limitations. Commands shown for inspecting rules do not modify the firewall. No custom \`DOCKER-USER\` filtering rules were added during this session.

---

## 1. Objectives and starting configuration

This exercise continued after [10 - Docker Networking, Container Management, and Recovery Testing](10-docker-networking-container-management-and-recovery.md).

Goals:

1. Publish Nginx from the Docker bridge onto Ubuntu's LAN IP.
2. Verify browser access and inspect Nginx HTTP logs.
3. Identify the Linux process listening on the published port.
4. Understand process IDs, parent process IDs, and threads.
5. Review UFW's default policies; enable it without losing SSH.
6. Investigate why Nginx is still reachable with UFW's default incoming deny policy.
7. Trace Docker-managed NAT and forwarding rules.

Relevant addresses:

| System | Address / port | Purpose |
|---|---|---|
| Proxmox management | \`192.168.1.200:8006\` | Hypervisor administration and VM console |
| Ubuntu VM 100 | \`192.168.1.22\` | Docker host and SSH server |
| Windows laptop, observed | \`192.168.1.21\` | SSH client and web browser |
| Docker bridge, \`docker0\` | \`172.17.0.1/16\` | Docker's internal network |
| Nginx container, observed | \`172.17.0.2:80\` | Container web server |
| Published Nginx endpoint | \`192.168.1.22:8080\` | Home LAN web access |

Container IPs and process IDs are observations from this session, not permanent identifiers.

## 2. Confirming port 8080 was not previously published

Executed on Ubuntu:

~~~bash
sudo docker port lab-web
~~~

**Observed:** No output. The original \`lab-web\` container had no published host port.

Checked whether Ubuntu already had a listening TCP socket on port 8080:

~~~bash
sudo ss -ltn '( sport = :8080 )'
~~~

**Observed:** Only column headings, no listening socket on TCP 8080.

Command components:

| Component | Meaning |
|---|---|
| \`ss\` | Socket inspection utility |
| \`-l\` | Listening sockets |
| \`-t\` | TCP |
| \`-n\` | Numeric IP addresses and port numbers |
| \`sport = :8080\` | Match local/source port 8080 in the socket listing |

A free TCP port avoids conflicts when publishing a container port.

## 3. Recreating Nginx with a published port

Port publishing cannot be added to an existing Docker container using \`docker update\`. The practice container had no custom persistent data, so it was stopped and removed:

~~~bash
sudo docker stop lab-web
sudo docker rm lab-web
~~~

Each command returned \`lab-web\`.

**Important:** Removing the container removes its writable container layer, not the downloaded \`nginx:alpine\` image. Do not do this with important unbacked-up application data.

Created the replacement container:

~~~bash
sudo docker run -d --name lab-web --restart unless-stopped -p 192.168.1.22:8080:80 nginx:alpine
~~~

**Observed:** Docker returned a long container ID.

| Component | Meaning |
|---|---|
| \`run\` | Create and start a container |
| \`-d\` | Detached/background mode |
| \`--name lab-web\` | Set container name |
| \`--restart unless-stopped\` | Automatic restart except after an intentional stop |
| \`-p\` | Publish a host port to a container port |
| \`192.168.1.22:8080:80\` | Bind Ubuntu LAN address, host port 8080, to container TCP port 80 |
| \`nginx:alpine\` | Nginx container image |

Verified publishing:

~~~bash
sudo docker port lab-web
~~~

**Actual output:**

~~~text
80/tcp -> 192.168.1.22:8080
~~~

This binds the host-side listening endpoint to Ubuntu's LAN IP rather than every host interface. **It does not restrict access to a single laptop, and does not by itself constitute a firewall policy.**

## 4. Testing Windows-to-container HTTP connectivity

From the Windows laptop browser, opened:

~~~text
http://192.168.1.22:8080
~~~

**Observed:** The default Nginx welcome page loaded.

Logical request path:

~~~text
Windows laptop: 192.168.1.21
   |
   | HTTP request to 192.168.1.22:8080
   v
Ubuntu VM 100 (through Proxmox vmbr0)
   |
   | Docker published-port networking
   v
Docker bridge (docker0)
   |
   v
Nginx container: 172.17.0.2:80
~~~

This demonstrated LAN connectivity, correct port publishing, and a functioning HTTP service. No router port forwarding was configured as part of this exercise.

## 5. Correlating the browser request with Nginx logs

Executed:

~~~bash
sudo docker logs --tail 15 lab-web
~~~

Selected observed access log entries:

~~~text
192.168.1.21 - - [21/Nov/2026:01:38:59 +0000] "GET / HTTP/1.1" 200 896
192.168.1.21 - - [21/Nov/2026:01:38:59 +0000] "GET /favicon.ico HTTP/1.1" 404 555
~~~

The error log also included:

~~~text
open() "/usr/share/nginx/html/favicon.ico" failed (2: No such file or directory)
~~~

Interpretation:

| Log detail | Meaning |
|---|---|
| \`192.168.1.21\` | The browser client's LAN address |
| \`GET /\` | Request for the website's root path |
| \`200\` | Homepage request succeeded |
| \`896\` | Response body bytes in this access log |
| \`GET /favicon.ico\` | Browser requested a tab icon |
| \`404\` | Icon file was not present |
| \`+0000\` | Log timestamps use UTC offset +00:00 |

A favicon 404 does **not** indicate a failure of the homepage, Docker port publishing, or LAN connectivity.

## 6. Inspecting the listening socket and process

Executed:

~~~bash
sudo ss -ltn '( sport = :8080 )'
~~~

Observed:

~~~text
LISTEN  0  4096  192.168.1.22:8080  0.0.0.0:*
~~~

The **Local Address** column identifies the bound address. The peer \`0.0.0.0:*\` on a listening socket does not indicate a bind on every interface.

Added \`-p\` to identify the owning process:

~~~bash
sudo ss -ltnp '( sport = :8080 )'
~~~

Observed:

~~~text
users:(("docker-proxy",pid=3246,fd=8))
~~~

| Field | Meaning |
|---|---|
| \`docker-proxy\` | Docker's user-space port publishing proxy |
| \`pid=3246\` | Process ID at time of test |
| \`fd=8\` | Open file descriptor referring to the socket |

Docker also installs kernel NAT/filter rules; the presence of \`docker-proxy\` does not mean every packet must necessarily pass through the proxy process.

## 7. Inspecting Linux process ancestry

Examined the Docker proxy process:

~~~bash
ps -fp 3246
~~~

Observed:

~~~text
UID   PID   PPID  CMD
root  3246  1183  /usr/bin/docker-proxy ...
~~~

Examined its parent:

~~~bash
ps -fp 1183
~~~

Observed:

~~~text
UID   PID   PPID  CMD
root  1183  1     /usr/bin/dockerd -H fd:// ...
~~~

The resulting process hierarchy was:

~~~text
systemd (PID 1)
   |
   +-- dockerd (PID 1183)
          |
          +-- docker-proxy (PID 3246)
~~~

- **PID:** Process identifier.
- **PPID:** Parent process identifier.
- **FD:** File descriptor, which can refer to a network socket.
- **systemd:** Ubuntu's init system and service manager.

Used a process tree:

~~~bash
pstree -p 1183
~~~

The tree showed \`docker-proxy(3246)\` below \`dockerd(1183)\` and threads in braces, for example \`{docker-proxy}(3247)\`.

Checked the proxy's threads:

~~~bash
ps -T -p 3246
~~~

Observed one PID (\`3246\`) with thread IDs/SPIDs \`3246\` through \`3252\`.

**Lesson:** Threads share a process but have their own thread IDs. A process tree helps connect an unfamiliar network listener to the service responsible for it.

## 8. UFW initial inspection: inactive

Executed:

~~~bash
sudo ufw status verbose
~~~

Initial result:

~~~text
Status: inactive
~~~

Examined netfilter rules despite UFW being inactive:

~~~bash
sudo nft list ruleset
~~~

Observed Docker-managed \`ip nat\` and \`ip filter\` tables, including DNAT and forwarding chains. Some tables carried warnings that they were managed through \`iptables-nft\`; those warnings were informational and did not indicate a failed inspection.

**Lesson:** Inactive UFW does not imply the Linux host has no active firewall or NAT rules.

Checked saved UFW user rules:

~~~bash
sudo ufw show added
~~~

Initial result:

~~~text
Added user rules (see 'ufw status' for running firewall):
(None)
~~~

## 9. Inspecting UFW's default policies

Executed:

~~~bash
sudo grep '^DEFAULT_' /etc/default/ufw
~~~

Observed:

~~~text
DEFAULT_INPUT_POLICY="DROP"
DEFAULT_OUTPUT_POLICY="ACCEPT"
DEFAULT_FORWARD_POLICY="DROP"
DEFAULT_APPLICATION_POLICY="SKIP"
~~~

| Policy | General meaning |
|---|---|
| INPUT DROP | Deny unsolicited inbound traffic unless allowed |
| OUTPUT ACCEPT | Permit outbound traffic by default |
| FORWARD DROP | Deny forwarded traffic unless other applicable rules allow it |
| APPLICATION SKIP | Default UFW application-profile policy setting; not a general packet filter |

The \`^\` character in \`grep\` anchors the pattern to the start of the line.

At this point these were configured defaults; UFW was not yet enabled.

## 10. Preparing safe SSH access before activating UFW

Before changing an active firewall, confirmed that the Proxmox VM console was accessible through:

~~~text
https://192.168.1.200:8006
~~~

Selected VM 100 and opened its **Console**. Successfully logged in as \`jansen\`. The console provides a recovery path if network SSH is interrupted.

Created an allow rule for inbound SSH:

~~~bash
sudo ufw allow 22/tcp
~~~

Observed:

~~~text
Rules updated
Rules updated (v6)
~~~

Verified saved rules:

~~~bash
sudo ufw show added
~~~

Observed:

~~~text
ufw allow 22/tcp
~~~

The rule permits port 22 from **Anywhere**, including its IPv6 equivalent when supported. This permits reaching SSH's authentication service; it does not grant a login by itself.

Earlier SSH hardening configured public-key authentication and disabled SSH password/keyboard-interactive authentication. Router/NAT reachability and SSH authentication remain distinct controls.

## 11. Updating Ubuntu and checking reboot requirement

Before enabling UFW, refreshed and upgraded packages:

~~~bash
sudo apt update
sudo apt upgrade
~~~

The package upgrade output was cleared, so the exact upgraded package list was **not captured**.

Checked for Ubuntu's reboot indicator:

~~~bash
if [ -f /var/run/reboot-required ]; then cat /var/run/reboot-required; else echo "No reboot required"; fi
~~~

Observed:

~~~text
No reboot required
~~~

No reboot was performed during this firewall activation step.

## 12. Activating and verifying UFW

With Proxmox console recovery access available and the SSH allowance saved, executed:

~~~bash
sudo ufw enable
~~~

Observed:

~~~text
Firewall is active and enabled on system startup
~~~

Verified:

~~~bash
sudo ufw status verbose
~~~

Observed:

~~~text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)

To             Action       From
22/tcp         ALLOW IN     Anywhere
22/tcp (v6)    ALLOW IN     Anywhere (v6)
~~~

A fresh Windows SSH login using the configured alias succeeded:

~~~powershell
ssh ubuntu-lab
~~~

**Verified:** UFW activated successfully, SSH remained accessible on TCP port 22, and Proxmox console recovery was available.

## 13. Docker-published port remains reachable with UFW active

After UFW was enabled, opened from Windows:

~~~text
http://192.168.1.22:8080
~~~

**Observed:** The Nginx welcome page still loaded, despite UFW's default incoming deny policy and no UFW rule specifically allowing port 8080.

This is a significant security lesson: Docker manages NAT and FORWARD-chain rules that can allow published container traffic without it being governed by the host's ordinary UFW INPUT rule path.

**Do not assume enabling UFW protects every Docker-published port.** Published port reachability and host firewall behavior must be tested explicitly.

## 14. Docker DNAT rule: host port to container port

Earlier \`sudo nft list ruleset\` output showed a Docker-managed NAT rule equivalent to:

~~~text
ip daddr 192.168.1.22 iifname != "docker0" tcp dport 8080 dnat to 172.17.0.2:80
~~~

Key terms:

| Component | Meaning |
|---|---|
| \`ip daddr 192.168.1.22\` | Match destination Ubuntu LAN IP |
| \`iifname != "docker0"\` | Match incoming interface other than Docker's bridge |
| \`tcp dport 8080\` | Match destination TCP port 8080 |
| \`dnat to 172.17.0.2:80\` | Rewrite destination to container IP and port |

**DNAT** is *Destination Network Address Translation*: it changes where a packet is addressed.

**DNAT is not an allow rule.** Separate filtering rules determine whether traffic is accepted or dropped.

## 15. Inspecting Docker's FORWARD filtering path

The following commands were **read-only**. They list rules, not alter them.

### 15.1 DOCKER-USER

~~~bash
sudo iptables -L DOCKER-USER -n -v
~~~

Observed:

~~~text
Chain DOCKER-USER (1 references)
 pkts bytes target prot opt in out source destination
~~~

There were **no custom rules** in this chain.

The \`(1 references)\` notation means another chain refers to it; it does not mean this chain contains one rule.

### 15.2 DOCKER-FORWARD

~~~bash
sudo iptables -L DOCKER-FORWARD -n -v
~~~

Observed targets and packet counters:

~~~text
29 3908 DOCKER-CT        all -- *       *
14 2476 DOCKER-INTERNAL  all -- *       *
14 2476 DOCKER-BRIDGE    all -- *       *
12 2372 ACCEPT           all -- docker0 *
~~~

The first three rules dispatch evaluation to other Docker chains. The final rule permits matching traffic arriving **from** \`docker0\` if earlier rules do not decide its fate.

Counters measure matching packets/bytes at the time of inspection and are not fixed values.

### 15.3 DOCKER-BRIDGE

~~~bash
sudo iptables -L DOCKER-BRIDGE -n -v
~~~

Observed:

~~~text
pkts bytes target  prot opt in out      source      destination
2    104   DOCKER  all  --  *  docker0  0.0.0.0/0   0.0.0.0/0
~~~

Traffic leaving through \`docker0\` is sent to the \`DOCKER\` filtering chain for evaluation.

### 15.4 DOCKER

~~~bash
sudo iptables -L DOCKER -n -v
~~~

Observed:

~~~text
pkts bytes target  prot in        out       destination   destination port
2    104   ACCEPT  tcp  !docker0  docker0   172.17.0.2    tcp dpt:80
0    0     DROP    all  !docker0  docker0   0.0.0.0/0
~~~

Interpretation:

- **ACCEPT:** Permits matching TCP traffic headed to \`172.17.0.2:80\` through \`docker0\`.
- **DROP:** Discards other matching forwarded traffic from outside the bridge if it reaches this rule.
- \`!docker0\`: Interface is **not** \`docker0\`.
- \`tcp dpt:80\`: Destination TCP port **80**, because the host port \`8080\` was already translated by DNAT.

The ACCEPT rule is specific to this container destination and port; it does not automatically expose every container's port 80.

## 16. Putting the traffic path together

Simplified view of the observed configuration:

~~~text
Windows 192.168.1.21
    |
    | TCP to 192.168.1.22:8080
    v
Ubuntu / Docker NAT PREROUTING
    |
    | DNAT -> 172.17.0.2:80
    v
Linux FORWARD filtering
    |
    +--> DOCKER-USER (no custom rules)
    |
    +--> DOCKER-FORWARD
            |
            +--> DOCKER-CT (connection tracking)
            +--> DOCKER-INTERNAL
            +--> DOCKER-BRIDGE
                    |
                    +--> DOCKER
                          |
                          +--> ACCEPT TCP to 172.17.0.2:80
    |
    v
docker0 --> Nginx container TCP 80
    |
    v
HTTP response to Windows
~~~

This is intentionally simplified: connection state, rule order, NAT, and other hooks also affect packet traversal. Not every packet visits every rule before a decision is made.

### Key distinctions

- **Port 22:** SSH into Ubuntu.
- **Host port 8080:** Nginx endpoint on Ubuntu's LAN IP.
- **Container port 80:** HTTP inside Nginx.
- **DNAT:** Rewrite packet destination.
- **ACCEPT / DROP:** Filtering decisions.
- **INPUT:** Primarily locally destined traffic.
- **FORWARD:** Traffic Ubuntu forwards between interfaces, including common Docker-published-port paths.

## 17. Security conclusions and limitations

1. **UFW is enabled**, with default deny for incoming/routed traffic and a permissive SSH rule for TCP 22.
2. **SSH was tested successfully after firewall activation.**
3. **Nginx was still reachable from the Windows laptop via 192.168.1.22:8080**, despite no UFW port 8080 allow rule.
4. **Docker's published-port NAT and filter rules were inspected and confirmed.**
5. **No custom DOCKER-USER firewall restrictions were added.**
6. **SSH's current UFW allow rule is broad** (\`Anywhere\`), although reachability is also constrained by the network path and SSH still requires authentication.
7. No public router port forwarding was configured during these exercises. This is **not** a full external-exposure audit.
8. Avoid directly editing Docker-managed \`iptables-nft\` chains without understanding their ownership and persistence.

### Outstanding work

- Determine an appropriate source-IP restriction for SSH and published services.
- Review Docker's recommended filtering approach for the installed engine/firewall backend.
- Test new rules cautiously, keeping Proxmox console access open.
- Verify security rules persist across reboot and container recreation.
- Continue with Docker volumes, Compose, and application data backup.

## 18. Troubleshooting workflow

When diagnosing a published container service:

1. Confirm the container runs: \`sudo docker ps\`.
2. Confirm host port publication: \`sudo docker port lab-web\`.
3. Inspect listening sockets/processes: \`sudo ss -ltnp '( sport = :8080 )'\`.
4. Check application output: \`sudo docker logs --tail 15 lab-web\`.
5. Test from the actual client (Windows browser or another HTTP client).
6. Inspect UFW status: \`sudo ufw status verbose\`.
7. Inspect relevant Docker-managed NAT/filter rules **read-only** before changing anything.
8. Keep a separate Proxmox VM console available while adjusting firewall policy.

**Method:** Observe → Investigate → Form a hypothesis → Test safely → Verify → Document.

## 19. Completion checklist

- [x] Verified initial container had no published port.
- [x] Checked host TCP 8080 was available.
- [x] Recreated Nginx with \`192.168.1.22:8080:80\` and \`unless-stopped\`.
- [x] Loaded Nginx from Windows.
- [x] Examined HTTP 200 and favicon 404 logs.
- [x] Identified listening \`docker-proxy\` process.
- [x] Traced \`systemd\` → \`dockerd\` → \`docker-proxy\`.
- [x] Identified proxy threads.
- [x] Inspected inactive UFW and existing Docker netfilter rules.
- [x] Inspected UFW default policies.
- [x] Prepared and verified the SSH allow rule.
- [x] Confirmed Proxmox console recovery access.
- [x] Enabled UFW and verified status.
- [x] Successfully reconnected over SSH.
- [x] Confirmed Nginx remained accessible with UFW active.
- [x] Inspected DOCKER-USER, DOCKER-FORWARD, DOCKER-BRIDGE, and DOCKER rules.
- [ ] Implement and test tighter rules for published Docker service access.
- [ ] Implement and test narrower SSH source restrictions.

## 20. Next session

Continue with **planning and safely testing restrictions on Docker-published service access**. Verify which clients should be allowed before changing forwarding rules, preserve console recovery access, and document changes plus test results. Do not assume UFW's INPUT policy alone protects Docker's published ports.

---

**Final result:** Successfully published Nginx on the Ubuntu LAN, traced its network/process behavior, enabled UFW while preserving SSH, and demonstrated why Docker-published service access requires separate verification and deliberate firewall policy.
