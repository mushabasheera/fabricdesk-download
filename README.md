# FabricDesk

Windows desktop app for day-to-day **Cisco ACI & Nexus Dashboard** operations. Multi-customer, runs locally on
your laptop. Built by Mushab Hamid.

**[Download the latest version](https://github.com/mushabasheera/fabricdesk-download/releases/latest)**. See [Download & install](#download--install).

Current version: **v0.6.0** (17 Dec 2026).

**New in v0.6.0: a new, faster interface.** The app is now a native desktop window (Qt) instead of a web page inside
WebView2: lower memory use, light / dark mode, a left menu you can collapse, and the same menus and checks as before.
Your customers, credentials, API Runner library and form templates are kept.

---

## Features

Tested on a real fabric (ACI 6.1, two sites) · ⚠️ partly tested · ⏳ not tested on a real fabric yet

| Menu | What it does | Result on Fabric |
|---|---|---|
| **Endpoint Locator** | Find an IP / MAC, or pull all endpoints (filter by one or more tenants / VRFs, EPG name) -> leaf / port, VLAN, tenant, VRF, BD, EPG, ESG, last change | ✅ (endpoint lookup, also used by Contract Check and Request Triage) |
| **Contract Check** | Is `src -> dst:port` permitted by ACI policy? Checks direct contracts, contract interfaces, vzAny, preferred group, unenforced VRF, contracts in tenant common, cross-VRF scope, stretched / shadow objects, ext-EPG (longest prefix, flags the 0.0.0.0/0 catch-all), firewall boundary. Multi-site: checked in **both sites** (`PARTIAL` when only one site permits). Shows who is the *consumer* and the *provider*. Leave the port empty to see which ports the contract opens. Manual input or import a request form (CSV / XLSX). One line per request; click it to see the consumer, provider and filter entries of each contract | ✅ |
| **Request Triage** | Upload a connectivity request form (Excel / CSV) or paste requests from chat. The app finds the columns itself (multi-row headers, merged cells, "same as above" blank cells, IP ranges, hostnames, TCP/UDP, mixed port lists), checks every row against the fabric and sorts it into **New contract / Add ports / Partial / Firewall / Not in fabric / Manual / Open**. Flags rows the form marks as done that are not open yet, and lists the **changes needed** per consumer / provider. Column mappings can be saved per customer | ✅ (~800-row form, two sites, about 10 s) |
| **Ping** | Multi-threaded from the laptop (Windows ICMP API, the same as `ping.exe`, so the round-trip time stays accurate while the app is busy; IP / CIDR / range / file input, live results, Stop button, log) or from a leaf (`iping -V tenant:vrf` over SSH) | ⚠️ laptop mode (needs no fabric API); leaf mode ⏳ |
| **Continuous Ping** | Pings every target round after round until you press Stop (or after a time limit), with N workers. Per IP: UP / DOWN, last and average RTT, loss, last reply, status since, number of changes, total downtime, plus a timestamped list of when each IP went down or came back (the screen shows the latest 200, the export holds the latest 5000). Light on the laptop, also with hundreds of IPs for hours. Targets typed in, from a file, or collected from the endpoints learned by the APIC (filter by one or more tenants / VRFs, EPG name); the collected list and the results export to CSV / Excel | ⚠️ pings from the laptop (needs no fabric API); Collect from APIC ⏳ |
| **Traceroute** | From the laptop (`tracert`) or from a leaf (`itraceroute -V tenant:vrf`) | ⚠️ laptop mode (needs no fabric API); leaf mode ⏳ |
| **API Runner** | **Templates** (an ordered list of API calls, e.g. "Configure Contract") -> **Library** (create API calls / import from Postman, assign to a template) -> **Environments** (Postman-style variables, several sets, Postman environment import). Run a template or selected API calls: choose environment + site, delay, CSV / XLSX test data (1 row = 1 iteration), **Preview iterations** before running, on error: stop / skip iteration / continue, result + error message **per iteration**. Login and tokens are handled by the app (no credentials needed in environments). Templates can be edited in place: name and description, add API calls from the Library, create or edit an API call directly from the template | ⚠️ against NDO; APIC writes ⏳ |
| **Change Diff** | Snapshot the config (tenant / `uni/infra`) before and after a change, then compare (added / removed / modified, alert when objects were deleted) | ⏳ |
| **Policy Hygiene** | Leftover and broken policy per site: broken contract references, contracts that permit nothing, half-used or unused contracts, unused filters, ESGs without selectors, EPGs without a bridge domain, empty BDs, unused VRFs. Severity + suggested action, Excel export | ✅ (findings checked by hand) |
| **Fault & Health** | Faults since a given time (by severity / keyword) + fabric, node and tenant health | ⏳ |
| **Leaf & Spine Health** (spines new) | Per leaf or spine (spines are marked "(spine)"; EPG / VLAN and TCAM are leaf data, so they stay empty on a spine): health score, CPU, memory, faults on that leaf, TCAM / capacity, port list, one line per port (status, speed, EPG / VLAN summary, SFP, CRC, errors, LLDP / CDP neighbor). **Click a port** -> details: reason the port is down, EPGs and VLANs on the port (encap and internal VLAN, trunk / access, through a port-channel / vPC, deployed or only configured), error counters, transceiver (PID / serial), optical Rx / Tx / temperature with warn / alarm thresholds (copper / UTP: *Not available*), LLDP / CDP | ✅ (CDP ⏳) |
| **Resource Check** | Free VLANs per pool / per IPG (AAEP -> domain -> pool), free ports per leaf or spine, TCAM / capacity per leaf or spine (Policy CAM, L2 / L3 endpoints, LPM, VLAN) + zoning rule count (leaves) | ⚠️ TCAM / capacity of leaves only; spines ⏳ |
| **Offline customer** (new) | For a fabric you cannot reach from the laptop: **Settings > Add offline customer**, then import one APIC configuration export (`.tar.gz`, JSON format) per site. No IP or credentials needed, and nothing is sent to the network. Policy Hygiene, Change Diff (any two backups of a site) and free VLANs in Resource Check work from the newest backup, with a "Data as of" banner. Other menus are greyed out because they need live data. Passwords, keys, certificates and the archive itself are not stored | ⚠️ two real exports (results match the same fabric's live data) |
| **Settings** | Customer wizard (APIC sites, NDO / ND cluster, SSH to leaf, Test Connection, firewall boundary, request-form column mapping), Export / Import per customer (pick which credentials, API Runner library and form templates go into the file, and what to take on import), Audit Log, Check for updates, **Add demo customer** (a sample fabric to try every menu without an APIC) | ✅ APIC and NDO login (3-node ND cluster) |

- Every result table can be exported to **CSV** and **Excel**.
- **Read-only towards the fabric.** Configuration changes only happen through the API Runner, after Preview
  iterations passes and you type the site name to confirm. Before writing to an APIC, the app can trigger a config
  snapshot automatically (roll back via Admin > Config Rollbacks).
- Several customers; pick the customer in the header. Each customer is set up once through the wizard.
- **Runs in the background**: while a check runs, its Run button becomes a **Stop** button. You can switch menus
  while a check is running: the left menu shows a status dot, you get a notification when it is done, and every page
  keeps its inputs and last result until you close the app.
- **Lost connection**: if the APIC / Nexus Dashboard cannot be reached (after one automatic retry), the check stops
  and a red alert tells you which controller and why, instead of running on and timing out.
- **Light / dark mode** (button at the top right) and a left menu you can collapse to icons only.
- **Update notification**: when a new version is released, a banner appears inside the app with the release notes
  and a Download button.

---

## Status & limitations

**Tested on a real fabric** (ACI 6.1, two sites): Endpoint Locator, Contract Check, Request Triage, Policy Hygiene,
Leaf Health (leaves), TCAM / capacity in Resource Check, API Runner against NDO, APIC and NDO login (3-node ND cluster),
background checks and the Stop button.

**Not tested on a real fabric yet**: Change Diff, Fault & Health, free VLANs / free ports in Resource Check, API
Runner writes to the APIC, Ping / Traceroute from a leaf, Collect from APIC in Continuous Ping, CDP neighbors and spines in
Leaf & Spine Health, an offline customer whose fabric cannot be reached, and the alert when the APIC / Nexus Dashboard connection drops.

**New interface (v0.6.0)**: every menu uses the same checks as v0.5.2, but the new window itself has only been tested
with the demo customer so far. Please report anything that looks or behaves differently from v0.5.2.

| Area | Missing / needs verification on a real fabric |
|---|---|
| Leaf & Spine Health | Tested on ACI 6.1 leaves only (spines not yet); CDP and optical thresholds may differ on other versions |
| Request Triage | Subnets and placeholders like `10.1.1.x` are not checked per host (Manual); IPs that only match a very broad external subnet are flagged "Low confidence"; firewall results rely on the boundary rules in the customer profile |
| Policy Hygiene | Findings are suggestions: check before deleting; clean up NDO-managed objects in NDO |
| Settings | Test Connection NDO / ND: reading the ND / NDO version is not verified yet |
| Endpoint Locator | ESG tag selectors, endpoint move history |
| Contract Check | Routing / L3Out is not checked (ALLOWED does not guarantee traffic flows), service graph / PBR, intersite vzAny per version |
| Ping / Traceroute | Leaf mode (SSH iping / itraceroute) not tested on a real leaf yet; no ND Connectivity Analysis yet |
| Continuous Ping | Pings from the laptop only (management / VPN path). A round waits for its slowest IPs, so many DOWN IPs make each round longer: raise Workers for large lists. Hosts that block ICMP always show DOWN |
| Offline customer | Contract Check and Request Triage are not available yet (a backup has no learned endpoints). XML exports are refused. Imported backups are not part of Export / Import |
| Fault & Health | No Nexus Dashboard anomalies yet |
| Resource Check | Access-policy interface selectors; TCAM numbers not yet compared side by side with the Capacity Dashboard GUI |
| Change Diff | No NDO template diff yet |
| API Runner | No automatic NDO backup before writes (take a manual backup first); Postman scripts (pre-request / test) are not executed |
| General | Windows 10 / 11 only (a Linux version is planned). The exe is signed with a self-signed certificate, so Windows may still show a warning |

Found a bug or a number that differs from the APIC GUI? Let Mushab Hamid know. Error messages in the app can be
selected and copied.

---

## Download & install

**[Open the download page](https://github.com/mushabasheera/fabricdesk-download/releases/latest)** and download
`FabricDesk.exe` (~42 MB) under **Assets**. No installation needed: just run the exe.

### Notes

If Windows shows "Windows protected your PC" (SmartScreen) or *Unknown publisher*, click **More info** >
**Run anyway**. The warning appears because the app has not been downloaded many times yet, not because it is
harmful.

## Getting started

1. Double-click `FabricDesk.exe`. The window appears in about 3 seconds. Nothing else needs to be installed.
2. **Settings > Add customer** > enter the APIC IPs per site (several cluster IPs allowed, comma-separated) +
   username / password > **Test Connection**.
3. Pick a menu on the left.

All data stays on your own laptop (`%APPDATA%\FabricDesk`). Passwords are stored encrypted (Windows DPAPI) and are
only sent to the APIC / Nexus Dashboard you entered yourself. Error log: `%APPDATA%\FabricDesk\logs\fabricdesk-qt.log`.

Sharing customers between engineers: **Settings > Export / Import** (`.fdbak` file, protected by a passphrase).
Per customer you choose which credentials go into the file (for example APIC DC1 only, or none) and whether the
API Runner library and form templates go with it. Tip: export **without** credentials if the APIC account is
personal.

## Updating

The app tells you when a new version is available (banner at the top, or **Settings > About > Check for
updates**). Click **Download**, then replace your old `FabricDesk.exe` with the new one. Your data and customers
are kept.
