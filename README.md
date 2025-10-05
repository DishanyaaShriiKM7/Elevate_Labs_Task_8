# 🛡️ Cybersecurity Internship – Task 8: Working with VPNs

**Intern:** Dishanyaa Shrii K M   
**Task - 8:** Working with VPNs  
**Tools Used:** ProtonVPN Free Tier, Windscribe Free, Kali Linux, Web Tools (whatismyipaddress.com, ipleak.net, speedtest.net)  
**Objective:** Understand the role of VPNs in protecting privacy and enabling secure communication.  

---

## **1️⃣ Objective**
- Gain hands-on experience with VPNs.  
- Understand how VPNs secure internet traffic and protect user privacy.  
- Learn to verify encryption, IP masking, and performance impact.  

---

## **2️⃣ Tools Used**
| Tool | Purpose |
|------|---------|
| ProtonVPN Free Tier | VPN client for secure connection |
| Windscribe Free | Optional alternative VPN client |
| Kali Linux | Operating system environment |
| Browser (Firefox/Chrome) | For IP verification & browsing |
| whatismyipaddress.com | Check public IP and location |
| ipleak.net / dnsleaktest.com | Verify DNS/WebRTC leaks |
| speedtest.net / speedtest-cli | Measure network speed with/without VPN |

---

## **3️⃣ Step-by-Step Procedure**

### **Step 1: Choose VPN & Create Account**
- Selected **ProtonVPN Free Tier**.  
- Signed up on [https://protonvpn.com](https://protonvpn.com).  

### **Step 2: Install VPN Client**
```bash
# Download ProtonVPN repo package
wget https://protonvpn.com/download/protonvpn-stable-release_1.0.8_all.deb

# Install repository package
sudo dpkg -i protonvpn-stable-release_1.0.8_all.deb
sudo apt update

# Install official ProtonVPN GTK GUI app
sudo apt install proton-vpn-gtk-app
```
**Step 3: Launch & Connect VPN**
# Launch GUI app
/usr/bin/protonvpn-app &

# Login with ProtonVPN account credentials
# Connected to Japan server (Free Tier)

**Step 4: Verify IP Change**
# Check current public IP
curl -s ifconfig.me && echo

# Alternatively, browse
https://whatismyipaddress.com

✅ IP displayed: Japan – [VPN IP]
✅ Real IP successfully masked.

**Step 5: Confirm Encrypted Traffic**

Verified HTTPS connection (padlock icon 🔒) while browsing.

Optional leak check:
# DNS Leak Test
# Visit https://www.dnsleaktest.com
# Run Extended Test and check servers

# WebRTC Leak Test
# Visit https://browserleaks.com/webrtc
# Ensure only VPN IP is visible

✅ No DNS or WebRTC leaks detected.

**Step 6: Disconnect VPN & Compare**

# Disconnect via GUI
# or CLI if using community tool
protonvpn disconnect

Without VPN:
| Parameter | Value                   |
| --------- | ----------------------- |
| IP        | India – [106.195.33.5] |
| Download  | [28.0 Mbps]               |
| Upload    | [10.3 Mbps]               |
| Ping      | [26 ms]                 |

With VPN (Japan Server):
| Parameter | Value            |
| --------- | ---------------- |
| IP        | Japan – [37.19.205.206] |
| Download  | [57.5 Mbps]        |
| Upload    | [10.1 Mbps]        |
| Ping      | [218 ms]          |

Observation: VPN reduces speed slightly due to encryption & routing distance but remains stable and secure.

**Step 7: Research VPN Encryption & Privacy**

Encryption: AES-256 (military-grade)
Protocols: OpenVPN, WireGuard
Privacy: Masks real IP, protects DNS queries, prevents ISP tracking

**Step 8: Summary of VPN Benefits & Limitations**

| Benefits                                 | Limitations                               |
| ---------------------------------------- | ----------------------------------------- |
| Hides real IP and physical location      | Slight reduction in speed                 |
| Encrypts internet traffic (HTTPS/TLS)    | Free VPNs may have bandwidth limits       |
| Protects on public Wi-Fi networks        | Some websites may block VPN IPs           |
| Prevents ISP tracking                    | Trust depends on provider’s no-log policy |
| Enables access to geo-restricted content | Distance affects ping & latency           |

**9️⃣ Outcome**

VPN successfully configured and tested.
Verified IP masking, encryption, and leak protection.
Compared network performance with and without VPN.
Gained practical understanding of VPN usage in cybersecurity for privacy and secure communication.

**10. Screenshots & Attachments**

[(Connection Status Screenshot)](https://github.com/DishanyaaShriiKM7/Elevate_Labs_Task_8/blob/main/Screenshot%20From%202025-10-05%2020-50-24.png)

[(Speed Test Screenshot 1)](https://github.com/DishanyaaShriiKM7/Elevate_Labs_Task_8/blob/main/Screenshot%20From%202025-10-05%2021-08-07.png)

[(Speed Test Screenshot 2)](https://github.com/DishanyaaShriiKM7/Elevate_Labs_Task_8/blob/main/Screenshot%20From%202025-10-05%2021-09-16.png)

[(DNS/Leak Test Screenshot 1)](https://github.com/DishanyaaShriiKM7/Elevate_Labs_Task_8/blob/main/Screenshot%20From%202025-10-05%2020-53-33.png)

[(DNS/Leak Test Screenshot 2)](https://github.com/DishanyaaShriiKM7/Elevate_Labs_Task_8/blob/main/Screenshot%20From%202025-10-05%2020-54-06.png)

[(DNS/Leak Test Screenshot 3)](https://github.com/DishanyaaShriiKM7/Elevate_Labs_Task_8/blob/main/Screenshot%20From%202025-10-05%2021-08-07.png)


**End of Report**
Prepared by: Dishanyaa Shrii K M
Date: 05/10/2025




