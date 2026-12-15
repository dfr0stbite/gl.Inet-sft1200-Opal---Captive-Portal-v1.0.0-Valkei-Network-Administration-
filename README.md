**Valkei Administration System Installer**

**GL.iNet GL-SFT1200 (Opal)**

**This installer deploys the Valkei Administration System on another GL.iNet GL-SFT1200 router using the same supported hardware and network configuration.**

Target hardware: GL.iNet GL-SFT1200 Opal  
Board identifier: `glinet,gl-sft1200`  
OpenWrt target: `siflower/sf19a28-fullmask`  
Architecture: MIPS  
Lua runtime: Lua 5.1  
Captive portal: NoDogSplash 2.1.1 (retained; not upgraded)

---
1. What the installer deploys
The package installs the Valkei administration dashboard, voucher validation and redemption services, statistics collector, captive-portal splash page, database initialization scripts, and persistent device-blocking integration.
Component	Purpose	Address / location
Administration dashboard	Voucher and device administration, reporting and password management	`http://192.168.8.1:18083/`
Voucher validation service	Validates voucher requests	`192.168.9.1:18081`
NoDogSplash voucher service	Redeems vouchers and passes successful authentication to NoDogSplash	`192.168.9.1:18085`
NoDogSplash gateway	Captive portal gateway	`192.168.9.1:2050`
Valkei application files	Application scripts and databases	`/etc/valkei`
Service startup	Starts and supervises Valkei services	`/etc/init.d/valkei`
Persistent MAC blocking	Restores and enforces blocked-device entries	`/usr/bin/gl_block.sh`
Expected network configuration
LAN interface: `br-lan`
LAN router address: `192.168.8.1/24`
Guest interface: `br-guest`
Guest router address: `192.168.9.1/24`
NoDogSplash gateway interface: `br-guest`
NoDogSplash gateway port: `2050`
Guest firewall zone: input `REJECT`, forward `REJECT`
Guest-to-WAN forwarding: must already be configured on the destination router
The installer expects this network configuration to exist before installation. It does not redesign the router's wireless or network configuration.
---
2. Package contents
`install.sh` — performs installation and post-install verification.
`preflight.sh` — checks hardware, firmware target, storage, dependencies and required router configuration.
`verify-install.sh` — checks installed files, permissions, Lua syntax, services, firewall integration and database schema.
`rollback.sh` — restores the files and configuration backed up by the installer.
`README.md` — installation and operational instructions.
`payload/` — Valkei application files, service scripts, database initializer and captive-portal page.
---
3. Requirements and pre-installation checks
The destination router must meet all of the following requirements:
It must be a GL.iNet GL-SFT1200 Opal with board identifier `glinet,gl-sft1200`.
It must use the supported `siflower/sf19a28-fullmask` OpenWrt target and MIPS architecture.
It must have at least 15 MB of free space on `/overlay`.
NoDogSplash 2.1.1 must already be installed, enabled and listening on TCP port `2050`.
NoDogSplash must use `br-guest` as its gateway interface.
The router must use LAN address `192.168.8.1` and guest address `192.168.9.1`.
The guest firewall zone must have input and forward policies set to `REJECT`.
The Valkei service ports `18081`, `18083` and `18085` must be available.
The required Lua runtime and modules must be available or installable from the router's configured package repositories.
The preflight script checks these conditions and stops if a required check fails. Do not bypass a failed preflight check by editing the installer unless the underlying router configuration has first been reviewed and corrected.
---
**4. Installation procedure
Step 1 — Back up the destination router**
Back up the destination router's configuration before installing. This installer is intended for a clean destination deployment, not for upgrading an existing Captive Portal.
**Step 2 — Transfer and extract the archive**
Transfer `valkei-installer-gl-sft1200.tar.gz` to the router. For example, place it in `/tmp`, then run:
```sh
cd /tmp
tar -xzf valkei-installer-gl-sft1200.tar.gz
cd valkei-installer
```
**Step 3 — Set script permissions**
```sh
chmod 700 install.sh preflight.sh verify-install.sh rollback.sh
```
**Step 4 — Run preflight**
```sh
./preflight.sh
```
Proceed only if the script reports that preflight passed.
**Step 5 — Install Valkei**
```sh
./install.sh
```
Run the installer as `root`. It installs missing required packages without running `opkg upgrade`, deploys the application files, initializes fresh databases, configures the required guest access rule and persistent block integration, and starts the Valkei services.
During installation, enter and confirm a new administrator password. The password must be 12–128 characters and contain at least one letter and one digit.
---
5. Administrator access
After successful installation, connect to the router's LAN and open:
http://192.168.8.1:18083/
Sign in using the administrator password created during installation.
The destination router receives a new administrator password hash. The source router's password hash is not copied.
---
6. Voucher and database behavior
The installer initializes a new, empty voucher inventory on the destination router.
New voucher codes use the `VK-XXXXXXXX` format.
Voucher validation uses the stored SHA-256 code hash.
Recoverable voucher codes are stored separately in the `voucher_secrets` table so authorized dashboard functions can reveal them.
Voucher records and secret codes are not copied from the source router.
Existing hash-only voucher records cannot be converted back into their original plaintext codes.
Soft-deleting an unused voucher marks it revoked and hides it from normal inventory.
Soft-deleting a redeemed voucher preserves its redeemed status and does not terminate an existing authenticated session.
Database locations
Voucher database: `/etc/valkei/valkei.db`
Statistics database: `/etc/valkei/stats.db`
The installer applies restrictive permissions to the application directory and database files.
Security consideration: Because voucher codes are recoverable for dashboard display, protect router administrator access and the `/etc/valkei` directory. Anyone with sufficient access to the router or its database files may be able to retrieve stored voucher codes.
---
7. Device management behavior
The dashboard provides separate device actions:
Remove Device: deauthenticates the device through NoDogSplash. It does not add the device to the persistent block list.
Block Device: applies the NoDogSplash block action and adds the device MAC address to the persistent firewall block mechanism.
Unblock Device: removes the persistent MAC block and clears the NoDogSplash block.
A blocked device may remain associated with the Wi-Fi radio. Blocking is intended to prevent normal guest-network and internet access; it is not a guarantee of Wi-Fi radio disassociation.
---
8. Verification
After installation, run:
```sh
./verify-install.sh
```
The verification script checks:
Required application and service files.
File and directory permissions.
Lua syntax and required modules.
NoDogSplash version.
Valkei service listeners on ports `18081`, `18083` and `18085`.
Guest firewall rule for voucher redemption.
Persistent MAC-block ipset and firewall rule.
SQLite integrity and required database schema.
Empty initial voucher inventory.
A successful verification confirms the checks performed by the script. It does not prove that every client-facing workflow works over Wi-Fi or the internet.
---
9. Required live acceptance tests
Perform these tests using a real wireless client after installation:
Open the dashboard from the LAN and sign in.
Generate a voucher and confirm that it appears in the voucher inventory.
Test the reveal/hide voucher-code function.
Connect a client to `Valkei_WiFi` and confirm that the captive-portal splash page appears.
Redeem a newly generated voucher and confirm that the client receives internet access.
Attempt to redeem the same voucher again and confirm that it is rejected.
Test Remove Device, Block Device and Unblock Device separately.
Confirm that traffic and connected-client statistics update.
Change the administrator password and verify that the old password no longer works.
These live tests are necessary because build-time checks cannot establish browser rendering, real wireless association, external internet reachability or complete captive-portal behavior.
---
10. Backup and rollback
Before making installation changes, the installer creates a backup directory similar to:
```text
/root/valkei-backup-YYYYMMDDHHMMSS
```
The backup includes the prior Valkei application directory (if present and empty), service init script, persistent block script, firewall configuration, block configuration and NoDogSplash splash page.
If a critical installation step fails after backup, the installer attempts automatic rollback and retains the backup directory.
To perform manual rollback, use the actual backup directory reported by the installer:
```sh
./rollback.sh /root/valkei-backup-YYYYMMDDHHMMSS
```
Replace the example timestamp with the real directory name.
Rollback limitation: Configuration and files are restored, but packages installed by `opkg` are not automatically uninstalled. Review the router after rollback and confirm service and firewall status.
---
11. Fail-safe behavior and limitations
The installer is designed to stop when required hardware, firmware, dependencies or critical installation tests fail. It refuses to overwrite a non-empty `/etc/valkei` directory or proceed when required service ports are already occupied.
The installer does not:
Upgrade NoDogSplash; version 2.1.1 is required and retained.
Copy voucher records, voucher secrets, administrator credentials, sessions, logs or blocked MAC entries from the source router.
Configure a different LAN/guest IP plan.
Prove end-to-end captive-portal operation without a live client test.
Automatically uninstall packages installed during a failed installation or rollback.
The package has undergone build-time checks, including shell syntax, database-schema checks and archive-integrity checks. It has not been validated through a complete installation and live acceptance test on every destination router. Treat the live acceptance tests in Section 9 as mandatory before putting the destination router into service.
---
12. Support and troubleshooting information
If installation or verification fails, retain the following information for diagnosis:
The complete error output from `preflight.sh`, `install.sh` or `verify-install.sh`.
The destination router's board and firmware identification.
The backup directory created by the installer.
Relevant service status and logs.
The output of:
```sh
nodogsplash -v
/etc/init.d/valkei status
netstat -lnt
uci show firewall
```
Do not share administrator passwords, voucher plaintext, password hashes or private client information when providing diagnostic output.
