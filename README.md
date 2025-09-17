# GPS AKSH Asset Tracking Device - User Guide

## 🛍️ About This Guide

I bought an AKSH asset tracker from a Chinese manufacturer and it took me quite a bit of time to find all the information about this device. Since the documentation was scattered and sometimes hard to locate, I decided to compile everything I discovered into this comprehensive guide to help other users get the most out of their AKSH GPS tracker.

**Device Information:**
- **Manufacturer:** AKSH (Chinese manufacturer)
- **Product:** GPS Asset Tracking Device
- **Documentation Source:** [GPS AKSH Asset tracking devices SMS Guide](https://www.scribd.com/document/859622313/Gps-AKSH-Asset-tracking-devices-SMS-2024-04-04-09-53-26-2)

**Mobile App:**
- **Google Play Store:** [AKSH GPS Tracker App](https://play.google.com/store/apps/details?id=com.fw.gps.aikashenghuogoogle)
- **Package Name:** `com.fw.gps.aikashenghuogoogle`
- **App Name:** AKSH GPS Tracker

> **Note:** This guide is based on community research and user experience. While the SMS commands have been tested and verified, always refer to your device's official documentation when available.

---

## 📋 Overview

The GPS AKSH Asset Tracking device is a comprehensive GPS tracking solution that allows you to monitor and control your assets remotely via SMS commands. This device offers real-time location tracking, emergency SOS features, speed monitoring, and various power management modes to suit different tracking needs.

**Key Features:**
- Real-time GPS tracking with Google Maps integration
- Emergency SOS functionality with up to 3 emergency contacts
- Speed limit alerts and monitoring
- Remote listening capabilities
- Multiple power modes for battery optimization
- Customizable alarms and notifications
- SMS-based command system for easy control

## ⚠️ Important Notes

- **Default Password:** `123456` (change this immediately after setup)
- **Phone Number Format:** Replace `136********` with your actual phone number (include country code when necessary)
- **Commands:** Not case-sensitive, but follow the specified format for best results
- **Security:** Only one admin number can control the device at a time

---

## 🚀 Quick Start Guide

### Step 1: Set Up Admin Control
First, bind your phone number as the admin to control the device:

```
admin123456 +31612345678
```
**Expected Reply:** `admin ok`

### Step 2: Change Default Password
For security, change the default password immediately:

```
password123456 666888
```
**Expected Reply:** `password ok`

### Step 3: Set Emergency Contacts
Configure up to 3 SOS numbers for emergencies:

```
101#+31612345678#
102#+31687654321#
103#+31611223344#
```
**Expected Reply:** `OK`

---

## ⚙️ Device Administration

### Admin Number Management
Set the primary phone number that can control the device:

**Command Format:** `admin[current_password] [phone_number]`

**Example:**
```
admin123456 +31612345678
```

### Password Management
Change your 6-digit device password for security:

**Command Format:** `password[old_password] [new_password]`

**Example:**
```
password123456 999888
```

---

## 🆘 Emergency & Security Features

### SOS Number Configuration
Set up emergency contacts who will be notified in case of emergencies:

| Function | Command Format | Example |
|----------|----------------|---------|
| Set SOS 1 (Admin) | `101#[phone_number]#` | `101#+31612345678#` |
| Set SOS 2 | `102#[phone_number]#` | `102#+31687654321#` |
| Set SOS 3 | `103#[phone_number]#` | `103#+31611223344#` |

### SOS Management Commands

| Function | Command | Reply |
|----------|---------|-------|
| Delete SOS 1 | `D101#` | `OK` |
| Delete SOS 2 | `D102#` | `OK` |
| Delete SOS 3 | `D103#` | `OK` |
| Check all SOS numbers | `C10#` | List of SOS numbers |

### Security Features

**Remote Monitoring (Listen-in):**
Send from admin or SOS number to receive a callback for listening:
```
88
```

**Device Arming/Disarming:**
- **Arm device:** `SF` (Reply: `SF OK`)
- **Disarm device:** `CF` (Reply: `CF OK`)

---

## 📍 Location Tracking

### Basic Location Commands

| Function | Command | Description |
|----------|---------|-------------|
| Get current position | `123` | Receive SMS with location data |
| Get Google Maps link | `G1234` | Receive Google Maps link to device location |

### Speed Monitoring
Set up speed limit alerts to be notified when the device exceeds a certain speed:

**Command Format:** `speed[password] [speed_limit]`

**Examples:**
- Set 80 km/h limit: `speed123456 080`
- Disable speed alerts: `speed123456 000`

**Expected Reply:** `speed ok`

---

## 📳 Alarms & Notifications

### Vibration Alarms

| Function | Command | Reply |
|----------|---------|-------|
| Enable SMS alert | `125#` | `OK` |
| Disable SMS alert | `126#` | `OK` |
| Enable phone vibrate | `122#` | `OK` |
| Disable phone vibrate | `121#` | `OK` |

**Set Vibration Duration:**
```
vibtime123456,10
```
(Sets vibration for 10 seconds; use 1-15 seconds, 0 to cancel)

### Battery Alerts

| Function | Command | Reply |
|----------|---------|-------|
| Enable low battery call alert | `251#` | `OK` |
| Disable low battery call alert | `250#` | `OK` |
| Enable low battery SMS alert | `261#` | `OK` |
| Disable low battery SMS alert | `260#` | `OK` |

---

## ⚙️ Device Settings

### Time Zone Configuration
Set the correct time zone for your location:

**Command Format:** `zone[password] [timezone_code]`

**Example:**
```
zone123456 e08
```
(Sets East 8th time zone)

### Language Settings
Switch device language:
```
109#
```

---

## ⚡ Power Management Modes

Choose the operating mode that best fits your tracking needs and battery life requirements:

### Normal Mode (NMOD)
Device stays online continuously for real-time tracking:
```
NMOD,123456
```

### Power Saving Mode (SMOD)
Device sleeps until activated by vibration or call:
```
SMOD,123456
```

### Intelligent Mode (TMOD)
Device wakes up and reports location at set intervals:

**Command Format:** `tmod,[password],[minutes]`

**Example:**
```
tmod,123456,15
```
(Reports every 15 minutes; range: 5-720 minutes)

### Sleep Timer
Set device to sleep when stationary:

**Command Format:** `sleep,[password],[minutes]`

**Examples:**
- Sleep after 10 minutes: `sleep,123456,10`
- Disable sleep: `sleep,123456,0`

---

## 📡 Advanced Network Settings

### APN Configuration
Configure internet settings for your SIM card provider:

| Function | Command Format | Example |
|----------|----------------|---------|
| Set APN name | `apn[password] [apn_name]` | `apn123456 internet` |
| Set APN username | `apnuser[password] [username]` | `apnuser123456 myuser` |
| Set APN password | `apnpasswd[password] [password]` | `apnpasswd123456 mypass` |

### Server Configuration
Set server for data transmission:

**Command Format:** `IP [ip_address] [port]`

**Example:**
```
IP 219.143.106.193 8500
```

---

## 🔧 System Management

### Status Query
Check device status and information:
```
CXZT
```

**Response includes:**
- Software version
- Device ID
- IP address
- Power status
- Working mode (N=Normal, S=Power Saving, T=Smart)
- Signal quality

### System Operations

| Function | Command | Reply |
|----------|---------|-------|
| Restart GPS module | `CQGPS` | `GPS reset OK!` |
| Restart device | `CQ` | `system reset OK!` |
| Factory reset ⚠️ | `FORMAT` | `OK` |

> **⚠️ Warning:** Factory reset will erase all your settings and return device to default configuration.

---

## 📞 Troubleshooting

### Common Issues

**Device not responding:**
1. Check SMS credit on your phone
2. Verify correct password is being used
3. Try restarting the device: `CQ`

**Location not accurate:**
1. Ensure device has clear view of sky
2. Restart GPS module: `CQGPS`
3. Wait a few minutes for GPS to acquire satellites

**Battery draining quickly:**
1. Switch to Power Saving Mode: `SMOD,123456`
2. Increase sleep interval: `sleep,123456,30`
3. Use Intelligent Mode with longer intervals

### Getting Help

If you continue experiencing issues:
1. Check device status with `CXZT`
2. Verify signal quality in the status response
3. Ensure SIM card has data plan and SMS credits
4. Contact technical support with your device status information

---

## 📚 Command Quick Reference

### Essential Commands
```bash
# Setup
admin123456 +31612345678    # Set admin number
password123456 999888       # Change password

# Location
123                         # Get position
G1234                      # Get Google Maps link

# Emergency
101#+31612345678#          # Set SOS 1
88                         # Remote listening

# Power modes
NMOD,123456                # Normal mode
SMOD,123456                # Power saving
tmod,123456,15             # Smart mode (15 min)

# System
CXZT                       # Check status
CQ                         # Restart device
```

### Safety Reminders
- Always test emergency features after setup
- Keep your admin phone number secure
- Regularly check battery status
- Update emergency contacts as needed
- Backup your settings before factory reset

---

*For technical support or additional features, refer to your device manual or contact customer support.*
