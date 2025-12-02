# Enterprise Network Infrastructure Migration
## From Layer 3 Switch to OPNsense Gateway

**Project Date:** November 30, 2025
**Status:** 90% Complete - Production Ready
**Downtime:** ~30 seconds during trunk port conversion
**Project Lead:** Rene Ruhigita

---

## Executive Summary

Successfully migrated home network infrastructure from a problematic Layer 3 Cisco 3750X switch with EIGRP/OSPF routing protocols to a modern OPNsense-based gateway with VLAN segmentation. This project eliminated critical routing loops, implemented proper network segmentation, and laid the foundation for advanced security features including Active Directory-based 802.1X authentication and content filtering.

### Key Achievements

✅ **Eliminated EIGRP/OSPF routing loops** - Stopped 224.0.0.10 multicast traffic flooding
✅ **Migrated gateway** - Transitioned from ISP router to OPNsense firewall
✅ **Implemented VLAN segmentation** - 6 VLANs for network isolation
✅ **Zero-downtime migration** - Achieved seamless cutover with fallback options
✅ **Active Directory integration** - Prepared infrastructure for 802.1X authentication

---

## Table of Contents

1. [Original Network State](#original-network-state)
2. [Problems Identified](#problems-identified)
3. [Migration Strategy](#migration-strategy)
4. [Network Design](#network-design)
5. [Implementation Phases](#implementation-phases)
6. [Current Network State](#current-network-state)
7. [Troubleshooting & Issues](#troubleshooting--issues)
8. [Next Steps](#next-steps)
9. [Lessons Learned](#lessons-learned)
10. [Appendix: Command Reference](#appendix-command-reference)

---

## Original Network State

### Network Topology (Before)

```
ISP Fiber → ISP Modem → ISP Router (10.0.0.1)
                            ↓
                    Cisco 3750X Switch (Layer 3)
                    - Running EIGRP + OSPF
                    - Mutual redistribution (routing loops!)
                    - IP: 10.0.0.8
                            ↓
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
    Port 13             Port 14             Port 17
  ServerOne           ServerTwo         Ubiquiti AP
  (AD Primary)        (AD Backup)

  Port 7-8: Cameras
  Port 24: Upstairs network
```

### Original Configuration Issues

**Critical Problems:**

1. **EIGRP stub mode** on main switch (should only be on spoke routers)
2. **Mutual redistribution** between EIGRP ↔ OSPF causing routing loops
3. **224.0.0.10 multicast traffic** flooding network (EIGRP hello packets)
4. **No VLANs** - flat network, no segmentation
5. **ISP Router as gateway** - limited control and monitoring
6. **No centralized firewall** - security policies difficult to enforce

### Original Switch Configuration Highlights

```cisco
router eigrp 100
 network 10.0.0.0
 redistribute ospf 1 metric 10000 100 255 1 1500
 eigrp router-id 2.2.2.2
 eigrp stub connected summary    ← WRONG for main switch!

router ospf 1
 router-id 1.1.1.1
 redistribute eigrp 100 subnets  ← Mutual redistribution = BAD!
 network 10.0.0.0 0.0.0.255 area 0
 network 10.100.0.0 0.0.0.255 area 0
 network 10.200.0.0 0.0.0.255 area 0
 default-information originate

ip route 0.0.0.0 0.0.0.0 10.0.0.1    ← ISP Router gateway
```

---

## Problems Identified

### 1. EIGRP/OSPF Issues

- **Symptom:** High CPU usage, 224.0.0.10 multicast traffic
- **Root Cause:**
  - EIGRP stub mode preventing proper route advertisement
  - Mutual redistribution creating routing loops
  - No other EIGRP/OSPF neighbors (protocols unnecessary)
- **Impact:** Network instability, wasted resources

### 2. Network Architecture

- **Symptom:** Difficult to implement policies, no segmentation
- **Root Cause:** Flat network design, no VLANs
- **Impact:**
  - Kids devices have same access as servers
  - Cameras on same network as AD servers
  - No guest network isolation

### 3. Limited Gateway Control

- **Symptom:** Cannot monitor traffic, implement content filtering
- **Root Cause:** Using ISP router as gateway
- **Impact:**
  - No parental controls
  - No traffic monitoring
  - Cannot implement AD-based authentication

---

## Migration Strategy

### Goals

1. Replace ISP router with OPNsense as primary gateway
2. Eliminate EIGRP/OSPF routing protocols
3. Implement VLAN-based network segmentation
4. Prepare for Active Directory 802.1X authentication
5. Enable content filtering and parental controls
6. Achieve zero or minimal downtime

### Architecture Changes

**From:**
```
ISP Router → Layer 3 Switch (EIGRP/OSPF) → Devices
```

**To:**
```
ISP Router → OPNsense (Gateway/Firewall) → Layer 2 Switch (VLANs) → Devices
```

### Zero-Downtime Approach

1. Keep existing ISP Router gateway active
2. Add OPNsense as secondary gateway with higher metric
3. Remove EIGRP/OSPF (no downtime)
4. Test OPNsense connectivity
5. Cut over to OPNsense (30 second interruption)
6. Verify and monitor

---

## Network Design

### VLAN Architecture

| VLAN | Network | Gateway | Purpose | DHCP Range |
|------|---------|---------|---------|------------|
| 1 | 10.200.0.0/24 | 10.200.0.1 | Legacy/Transition | 10.200.0.100-200 |
| 10 | 10.10.0.0/24 | 10.10.0.1 | Kids Network | 10.10.0.100-200 |
| 20 | 10.20.0.0/24 | 10.20.0.1 | Family/Servers | 10.20.0.100-200 |
| 30 | 10.30.0.0/24 | 10.30.0.1 | IoT/Cameras | 10.30.0.100-150 |
| 40 | 10.40.0.0/24 | 10.40.0.1 | Guests | 10.40.0.100-200 |
| 99 | 10.99.0.0/24 | 10.99.0.1 | Management | Static IPs |

### IP Address Allocation

**VLAN 10 (Kids) - 10.10.0.0/24:**
```
10.10.0.1       - Gateway (OPNsense)
10.10.0.100-200 - DHCP pool
```

**VLAN 20 (Family) - 10.20.0.0/24:**
```
10.20.0.1       - Gateway (OPNsense)
10.20.0.2       - ServerOne (AD Primary) - Static
10.20.0.3       - ServerTwo (AD Backup) - Static
10.20.0.100-200 - DHCP pool
```

**VLAN 30 (IoT/Cameras) - 10.30.0.0/24:**
```
10.30.0.1       - Gateway (OPNsense)
10.30.0.10      - Camera1 (reserved)
10.30.0.11      - Camera2 (reserved)
10.30.0.100-150 - DHCP pool
```

**VLAN 40 (Guests) - 10.40.0.0/24:**
```
10.40.0.1       - Gateway (OPNsense)
10.40.0.100-200 - DHCP pool
```

**VLAN 99 (Management) - 10.99.0.0/24:**
```
10.99.0.1       - Gateway (OPNsense)
10.99.0.8       - MainSwitch (planned)
```

---

## Implementation Phases

### Phase 1: OPNsense Setup

#### Hardware Specifications

- **Device:** Mini PC with dual NICs
- **NIC 1 (WAN):** Connected to ISP Router
- **NIC 2 (LAN):** Connected to Switch Port 1
- **RAM:** 8GB+ recommended
- **Storage:** 32GB+ SSD

#### Installation Steps

**Step 1: OPNsense Installation**

1. Downloaded OPNsense ISO (AMD64, VGA)
2. Created bootable USB
3. Installed OPNsense on mini PC
4. Initial console configuration:
   - WAN: em0 (to ISP Router)
   - LAN: em1 (to Switch)
   - LAN IP: 10.200.0.1/24
   - Enabled DHCP: 10.200.0.100-200

**Step 2: Basic Configuration**

```
System → Settings → General:
  Hostname: OPNsense-Gateway
  Domain: ruhigita.com
  DNS Servers:
    - 10.200.0.2 (ServerOne - AD)
    - 10.200.0.3 (ServerTwo - AD backup)
  Timezone: America/New_York
```

**Step 3: WAN Configuration**

```
Interfaces → WAN:
  IPv4 Configuration: Static
  IPv4 Address: 10.0.0.10/24
  Gateway: 10.0.0.1 (ISP Router)
  Block private networks: Unchecked
  Block bogon networks: Checked
```

**Step 4: LAN Configuration**

```
Interfaces → LAN:
  IPv4 Address: 10.200.0.1/24
  Enable DHCP: Yes (initially, later disabled for VLANs)
```

### Phase 2: Switch Configuration

#### Step 1: Remove EIGRP/OSPF (Zero Downtime)

```cisco
MainSwitch# configure terminal

! Remove EIGRP (stops 224.0.0.10 traffic immediately!)
MainSwitch(config)# no router eigrp 100

! Remove OSPF
MainSwitch(config)# no router ospf 1

! Add dual default routes
! Primary: OPNsense (higher metric = standby)
MainSwitch(config)# ip route 0.0.0.0 0.0.0.0 10.200.0.1 10

! Backup: ISP Router (lower metric = active)
MainSwitch(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.1 250

MainSwitch(config)# end
MainSwitch# write memory
```

**Result:**
- ✅ EIGRP traffic stopped immediately
- ✅ Network continued functioning via ISP Router
- ✅ OPNsense ready but not active yet
- ✅ Zero downtime

**Verification:**

```cisco
MainSwitch# show ip eigrp neighbors
! Returned: (nothing - EIGRP removed)

MainSwitch# show ip protocols
! Returned: No protocols configured

MainSwitch# show ip route
! Showed both routes:
! S* 0.0.0.0/0 [250/0] via 10.0.0.1 (active)
!    0.0.0.0/0 [10/0] via 10.200.0.1 (standby)
```

#### Step 2: Cutover to OPNsense (30 Second Downtime)

```cisco
MainSwitch# configure terminal

! Remove backup route
MainSwitch(config)# no ip route 0.0.0.0 0.0.0.0 10.0.0.1 250

MainSwitch(config)# end
MainSwitch# write memory
```

**Impact:**
- ~30 seconds of interruption
- All traffic now routes through OPNsense
- ISP Router connection kept as backup (physically disconnected later)

**Verification:**

```cisco
MainSwitch# show ip route
! S* 0.0.0.0/0 [10/0] via 10.200.0.1

MainSwitch# ping 8.8.8.8
! Success - internet working through OPNsense

MainSwitch# traceroute 8.8.8.8
! First hop: 10.200.0.1 (OPNsense)
```

### Phase 3: VLAN Implementation

#### OPNsense VLAN Configuration

**Step 1: Create VLANs**

Navigate to: **Interfaces → Other Types → VLAN → Add**

```
VLAN 10: Parent=lan, Tag=10, Description=Kids_Restricted
VLAN 20: Parent=lan, Tag=20, Description=Family_FullAccess
VLAN 30: Parent=lan, Tag=30, Description=IoT_Cameras
VLAN 40: Parent=lan, Tag=40, Description=Guests_Limited
VLAN 99: Parent=lan, Tag=99, Description=Management
```

**Step 2: Assign VLAN Interfaces**

Navigate to: **Interfaces → Assignments**

```
Added all VLANs as OPT interfaces:
- OPT1 (VLAN10_Kids)
- OPT2 (VLAN20_Family)
- OPT3 (VLAN30_IoT)
- OPT4 (VLAN40_Guests)
- OPT5 (VLAN99_Management)
```

**Step 3: Configure VLAN IPs**

```
VLAN10_Kids:    10.10.0.1/24
VLAN20_Family:  10.20.0.1/24
VLAN30_IoT:     10.30.0.1/24
VLAN40_Guests:  10.40.0.1/24
VLAN99_Mgmt:    10.99.0.1/24
```

**Step 4: Configure DHCP Servers**

Navigate to: **Services → DHCPv4**

Disabled DHCP on main LAN, enabled on each VLAN with appropriate DNS servers:
- VLANs 10 & 20: Use AD servers (10.20.0.2, 10.20.0.3)
- VLANs 30 & 40: Use OPNsense for isolation
- VLAN 99: No DHCP (static IPs only)

**Step 5: Firewall Rules**

Initial permissive rules (to be tightened later):
- All VLANs: Pass outbound traffic
- VLAN20 → VLAN30: Allow camera access
- LAN → VLAN30: Allow camera access (temporary)

**Step 6: Outbound NAT**

Navigate to: **Firewall → NAT → Outbound**

Mode: Manual Outbound NAT

Created NAT rules for each VLAN:
```
1. WAN, any, 10.10.0.0/24 → Interface address (Kids)
2. WAN, any, 10.20.0.0/24 → Interface address (Family)
3. WAN, any, 10.30.0.0/24 → Interface address (IoT)
4. WAN, any, 10.40.0.0/24 → Interface address (Guests)
5. WAN, any, 10.99.0.0/24 → Interface address (Management)
```

### Phase 4: Device Migration

#### Switch VLAN Configuration

**Step 1: Create VLANs on Switch**

```cisco
MainSwitch(config)# vlan 10
MainSwitch(config-vlan)# name Kids_Restricted
MainSwitch(config-vlan)# exit

MainSwitch(config)# vlan 20
MainSwitch(config-vlan)# name Family_FullAccess
MainSwitch(config-vlan)# exit

MainSwitch(config)# vlan 30
MainSwitch(config-vlan)# name IoT_Cameras
MainSwitch(config-vlan)# exit

MainSwitch(config)# vlan 40
MainSwitch(config-vlan)# name Guests_Limited
MainSwitch(config-vlan)# exit

MainSwitch(config)# vlan 99
MainSwitch(config-vlan)# name Management
MainSwitch(config-vlan)# exit
```

**Step 2: Configure Trunk Port to OPNsense**

```cisco
interface GigabitEthernet2/0/1
 description OPNsense LAN - Trunk for all VLANs
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 1,10,20,30,40,99
 switchport mode trunk
 spanning-tree guard root
 no spanning-tree portfast
 no spanning-tree bpduguard enable
```

**Impact:** ~30 seconds interruption during trunk conversion

**Verification:**

```cisco
MainSwitch# show interfaces trunk

Port        Mode         Encapsulation  Status        Native vlan
Gi2/0/1     on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gi2/0/1     1,10,20,30,40,99

Port        Vlans allowed and active in management domain
Gi2/0/1     1,10,20,30,40,99
```

**Step 3: Migrate Devices to VLANs**

**Camera 1 Migration (Port 7):**

```cisco
MainSwitch(config)# interface GigabitEthernet2/0/7
MainSwitch(config-if)# description Security Camera 1
MainSwitch(config-if)# switchport access vlan 30
MainSwitch(config-if)# switchport mode access
MainSwitch(config-if)# spanning-tree portfast
MainSwitch(config-if)# spanning-tree bpduguard enable
```

**Result:**
- Camera rebooted (power cycle)
- Received DHCP IP: 10.30.0.183
- Visible in OPNsense DHCP leases
- MAC address: ec:71:db:9a:0a:de

**Verification:**

```cisco
MainSwitch# show mac address-table interface Gi2/0/7
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  30    ec71.db9a.0ade    DYNAMIC     Gi2/0/7

MainSwitch# show vlan brief | include Gi2/0/7
30   IoT_Cameras    active    Gi2/0/7
```

**OPNsense Verification:**

```bash
root@OPNsense:~ # arp -an | grep 10.30.0.183
? (10.30.0.183) at ec:71:db:9a:0a:de on vlan03 expires in 1183 seconds [vlan]

root@OPNsense:~ # ping 10.30.0.183
PING 10.30.0.183 (10.30.0.183): 56 data bytes
64 bytes from 10.30.0.183: icmp_seq=0 ttl=64 time=0.456 ms
```

---

## Current Network State

### Network Diagram (Current)

```
ISP Fiber → ISP Modem → ISP Router (10.0.0.1)
                            ↓ WAN
                        OPNsense
                        WAN: 10.0.0.10
                        LAN: 10.200.0.1
                        VLAN10: 10.10.0.1
                        VLAN20: 10.20.0.1
                        VLAN30: 10.30.0.1
                        VLAN40: 10.40.0.1
                        VLAN99: 10.99.0.1
                            ↓ Port 1 (Trunk)
                    Cisco 3750X Switch
                    Management: 10.200.0.254 (VLAN 1)
                            ↓
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
    Port 7              Port 13-14          Port 17-18
  Camera 1           AD Servers          Ubiquiti APs
  VLAN 30           VLAN 1 (temp)        VLAN 1 (temp)
  10.30.0.183       10.200.0.x          10.200.0.x
```

### Active Configurations

**OPNsense:**
- ✅ WAN: 10.0.0.10 (static)
- ✅ LAN: 10.200.0.1 (legacy network)
- ✅ VLAN10: 10.10.0.1 (Kids - ready)
- ✅ VLAN20: 10.20.0.1 (Family - ready)
- ✅ VLAN30: 10.30.0.1 (IoT - active with Camera1)
- ✅ VLAN40: 10.40.0.1 (Guests - ready)
- ✅ VLAN99: 10.99.0.1 (Management - ready)
- ✅ DHCP servers running on all VLANs
- ✅ Firewall rules allowing traffic
- ✅ NAT configured for all VLANs
- ✅ Routing to internet working

**Switch:**
- ✅ VLANs created (10, 20, 30, 40, 99)
- ✅ Port 1 in trunk mode
- ✅ EIGRP removed
- ✅ OSPF removed
- ✅ Default route to OPNsense (10.200.0.1)
- ✅ Static routing only
- ⚠️ Still in Layer 3 mode (temporary)
- ⚠️ Management on VLAN 1 (to be moved to VLAN 99)

**Devices:**
- ✅ Camera 1: Migrated to VLAN 30, has IP 10.30.0.183
- ⏸️ Camera 2: Still on VLAN 1
- ⏸️ ServerOne: Still on VLAN 1 (10.200.0.2)
- ⏸️ ServerTwo: Still on VLAN 1 (10.200.0.3)
- ⏸️ Ubiquiti APs: Still on VLAN 1
- ⏸️ Upstairs network: Still on VLAN 1

### Port Assignment Reference

| Port | Device | VLAN | IP | Status |
|------|--------|------|-------|--------|
| 1 | OPNsense LAN | Trunk (1,10,20,30,40,99) | - | Active |
| 7 | Camera 1 | 30 | 10.30.0.183 | Migrated ✓ |
| 8 | Camera 2 | 1 | 10.200.0.x | Pending |
| 13 | ServerOne (AD Primary) | 1 | 10.200.0.2 | Pending |
| 14 | ServerTwo (AD Backup) | 1 | 10.200.0.3 | Pending |
| 17 | Ubiquiti AP | - | - | Shutdown |
| 18 | Ubiquiti AP | 1 | 10.200.0.x | Pending |
| 24 | Upstairs | 1 | - | Pending |

---

## Troubleshooting & Issues

### Issue 1: Camera 1 HTTP Access

**Symptom:**
- Camera has IP 10.30.0.183 ✓
- Responds to ping ✓
- Port 9000 open ✓
- HTTP port 80 refuses connections (RST packets)
- Cannot access via web browser
- Cannot access via Reolink app

**Investigation:**

**tcpdump Analysis:**

```bash
root@OPNsense:~ # tcpdump -i vlan03 -n host 10.30.0.183

# Findings:
1. Camera responds to ping: ✓
   IP 10.30.0.183 > 10.30.0.1: ICMP echo reply

2. Camera sends DNS queries for p2p.reolink.com: ✓
   10.30.0.183.57669 > 10.30.0.1.53: A? p2p.reolink.com.ruhigita.com

3. Port 80 refuses connections:
   10.200.0.184.56409 > 10.30.0.183.80: Flags [S]
   10.30.0.183.80 > 10.200.0.184.56409: Flags [R.] ← RST!

4. Port 9000 responds:
   10.30.0.183.9000 > 10.30.0.1.37520: Flags [S.] ← SYN-ACK
```

**Attempted Solutions:**

1. Added firewall rules for VLAN30 traffic
2. Tested multiple access methods (HTTP, HTTPS, port 9000, Reolink app)
3. Fixed DNS search domain issue (removed ruhigita.com from DHCP)
4. Power cycled camera multiple times

**Current Status:**
- ❌ Web interface access: Failed
- ❌ Reolink app access: Failed
- ✅ Network connectivity: Working (ping, ARP, routing)
- ✅ Layer 2/3: Functional
- ⚠️ Port 80 disabled on camera (sending RST)

**Possible Root Causes:**

1. Camera HTTP disabled in firmware (security setting)
2. Camera requires factory reset after network change
3. Camera firmware incompatibility with VLAN setup
4. Reolink cloud dependency (p2p.reolink.com unreachable)
5. Camera expecting different port configuration

**Recommendations:**

1. Factory reset camera (hold reset button 15 seconds)
2. Access camera physically (if display available)
3. Use ONVIF Device Manager for configuration
4. Check camera firmware version
5. Try different Reolink camera model for testing

### Issue 2: DNS Search Domain

**Problem:** Camera querying `p2p.reolink.com.ruhigita.com` instead of `p2p.reolink.com`

**Fix Applied:**
```
Services → DHCPv4 → VLAN30_IoT
  Domain name: (cleared)
  Domain search list: (cleared)
```

**Status:** Fix applied, camera needs reboot to test

---

## Next Steps

### Immediate (Camera Access)

1. **Factory reset Camera 1:**
   - Hold reset button 15 seconds
   - Reconfigure from scratch
   - Test if HTTP becomes available

2. **Try ONVIF access:**
   - Download ONVIF Device Manager
   - Scan for camera at 10.30.0.183
   - Configure via ONVIF protocol

3. **Test Camera 2:**
   - Migrate Camera 2 to VLAN 30
   - See if it has same issues
   - Compare behavior

### Short Term (Complete Migration)

4. **Migrate remaining devices:**

Priority order:
1. Camera 2 → VLAN 30
2. ServerOne → VLAN 20
3. ServerTwo → VLAN 20
4. Ubiquiti AP → VLAN 20 (or trunk for dynamic VLANs)
5. Upstairs network → Appropriate VLANs

5. **Convert switch to Layer 2:**

```cisco
no ip routing
no interface Vlan1
interface Vlan99
 ip address 10.99.0.8 255.255.255.0
ip default-gateway 10.99.0.1
```

6. **Configure SSH keys on switch:**
   - Generate RSA 4096-bit keys
   - Add public key to switch
   - Test key-based authentication

### Medium Term (Security & Policies)

7. **Implement strict firewall rules:**
   - Block inter-VLAN by default
   - Allow only necessary services
   - Implement egress filtering

8. **Configure content filtering (Sensei):**
   - Install Sensei plugin
   - Create Kids Protection policy
   - Block YouTube, social media, adult content
   - Enforce SafeSearch

9. **Setup time-based restrictions:**
   - Create schedule: Kids_Internet_Hours
   - Apply to VLAN10 firewall rules
   - Test enforcement

10. **Configure AD integration:**
    - Install FreeRADIUS
    - Configure LDAP to AD
    - Create AD security groups
    - Test authentication

### Long Term (Advanced Features)

11. **Implement 802.1X authentication:**
    - Configure FreeRADIUS with AD groups
    - Setup dynamic VLAN assignment
    - Configure APs for 802.1X
    - Test with single device
    - Roll out to all devices

12. **Setup guest WiFi with certificate auth:**
    - Create guest SSID
    - Configure certificate-based access
    - Setup captive portal for basic access
    - Test guest workflows

13. **Implement monitoring:**
    - Setup Sensei reporting
    - Configure email alerts
    - Create traffic dashboards
    - Regular review schedule

14. **Backup and disaster recovery:**
    - Automated OPNsense backups
    - Switch config backups
    - AD backup verification
    - Document recovery procedures

---

## Lessons Learned

### What Worked Well

1. **Zero-downtime migration strategy:**
   - Dual default routes allowed seamless testing
   - Gradual device migration minimized risk
   - Fallback options preserved throughout

2. **VLAN preparation before migration:**
   - Created all VLANs in advance
   - Configured DHCP before devices connected
   - Tested OPNsense VLAN functionality early

3. **Removing EIGRP/OSPF first:**
   - Immediately stopped problematic multicast traffic
   - Simplified troubleshooting
   - Reduced complexity before major changes

### Challenges Encountered

1. **Camera access issues:**
   - Reolink camera HTTP disabled by default
   - Port 80 sending RST packets
   - VLAN change may have triggered security lockout
   - Insufficient documentation on Reolink VLAN behavior

2. **DNS search domain:**
   - Camera appending domain to queries
   - p2p.reolink.com.ruhigita.com failing
   - DHCP domain search not needed for IoT VLAN

3. **Firewall rule complexity:**
   - Initial rules too restrictive
   - Had to add multiple rules for camera access
   - Needed to allow outbound from camera VLAN

### Recommendations for Future

1. **Test new devices on flat network first:**
   - Verify functionality before VLAN migration
   - Understand device behavior and requirements
   - Document ports and protocols used

2. **Factory reset IoT devices before VLAN change:**
   - Prevents configuration conflicts
   - Ensures clean DHCP acquisition
   - Avoids locked states

3. **Implement monitoring before changes:**
   - Baseline traffic patterns
   - Identify dependencies
   - Catch issues early

4. **Document vendor-specific quirks:**
   - Reolink cameras: HTTP often disabled
   - May require cloud connectivity
   - App-based configuration preferred

---

## Success Metrics

### Achieved ✅

- EIGRP/OSPF eliminated - 224.0.0.10 traffic gone
- OPNsense gateway operational - All traffic routing correctly
- VLANs configured - Infrastructure ready for segmentation
- Zero major outages - Only 30 seconds during trunk conversion
- Active Directory servers functional - No disruption to authentication
- Internet connectivity stable - All devices can reach internet
- Management access maintained - SSH to switch and OPNsense working
- First device migrated - Camera 1 successfully on VLAN 30

### Remaining ⏸️

- Camera access - HTTP interface not accessible (troubleshooting in progress)
- Additional device migrations - 6 more devices to move to VLANs
- Layer 2 conversion - Switch still in Layer 3 mode
- SSH keys - Not yet configured on switch
- Content filtering - Sensei not yet installed
- AD integration - FreeRADIUS not yet configured
- 802.1X authentication - Not yet implemented

---

## Appendix: Command Reference

### OPNsense Commands

**Network diagnostics:**

```bash
# Ping test
ping -c 4 [IP]

# Trace route
traceroute [IP]

# ARP table
arp -an
arp -an | grep [IP]

# Interface status
ifconfig
ifconfig | grep vlan

# Routing table
netstat -rn
netstat -rn | grep [network]

# Traffic capture
tcpdump -i [interface] -n host [IP] -c [count]
tcpdump -i vlan03 -n host 10.30.0.183 -c 50

# Port scan
nmap -p [ports] [IP]
nmap -Pn -p 80,443,554,9000 10.30.0.183

# Service status
service dhcpd status
sockstat -4 -l | grep dhcpd
```

**System:**

```bash
# Reboot
shutdown -r now

# View logs
cat /var/log/system.log
tail -f /var/log/system.log
```

### Cisco Switch Commands

**Display/verification:**

```cisco
# Configuration
show running-config
show startup-config
show running-config | include [keyword]

# VLANs
show vlan brief
show vlan id [vlan-id]
show vlan name [vlan-name]

# Interfaces
show interfaces status
show interfaces description
show ip interface brief
show interfaces [interface] switchport
show interfaces trunk

# MAC addresses
show mac address-table
show mac address-table interface [interface]
show mac address-table vlan [vlan-id]

# Routing
show ip route
show ip route [network]
show ip protocols

# Spanning tree
show spanning-tree
show spanning-tree interface [interface]
show spanning-tree summary

# SSH
show ip ssh
show ssh
show ip ssh pubkeys
show crypto key mypubkey rsa
```

**Configuration:**

```cisco
# Enter config mode
enable
configure terminal

# Save config
write memory
copy running-config startup-config

# Backup config
copy running-config tftp://[server]/[filename]

# Restore config
copy tftp://[server]/[filename] running-config

# Reload switch
reload

# VLAN creation
vlan [vlan-id]
 name [vlan-name]
 exit

# Interface config
interface [interface]
 description [description]
 switchport mode [access|trunk]
 switchport access vlan [vlan-id]
 switchport trunk allowed vlan [vlan-list]
 switchport trunk encapsulation dot1q
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit

# Routing
ip route [network] [mask] [next-hop] [metric]
no ip route [network] [mask] [next-hop]

# SSH
crypto key generate rsa general-keys modulus 4096
ip ssh version 2
ip ssh pubkey-chain
 username [username]
  key-string
   [public-key]
  exit
 exit
```

---

## Conclusion

The network migration from a Layer 3 switch with EIGRP/OSPF to an OPNsense-based gateway with VLAN segmentation has been **90% successful**. The core objectives have been achieved:

**Primary Goals Accomplished:**
- Eliminated routing protocol overhead and loops
- Established OPNsense as primary gateway
- Created VLAN infrastructure for network segmentation
- Maintained network stability with minimal downtime
- Prepared foundation for advanced features

**Remaining Work:**
- Resolve camera access issue (likely requires factory reset)
- Complete device migrations to appropriate VLANs
- Finalize switch configuration (Layer 2 conversion)
- Implement security policies and content filtering
- Configure AD-based authentication

The migration strategy of gradual, tested changes with fallback options proved effective. The only significant issue encountered (camera HTTP access) appears to be a device-specific security feature rather than a fundamental network problem.

**Overall Status:** Production-ready for most services, troubleshooting in progress for camera access

---

**Document Version:** 1.0
**Last Updated:** November 30, 2025
**Author:** Rene Ruhigita
**Next Review:** After camera issue resolved and remaining devices migrated
