# ⚙️ Basic Setup for Rivan Home Labs

This section provides the foundational steps to connect and configure hardware devices for your home lab network.

---

[![GitHub Stars](https://img.shields.io/github/stars/yyynnot/Take-Home-Lab.svg?style=social)](https://github.com/yyynnot/Take-Home-Lab/stargazers)

## 🔌 Task 1 - Device Configuration and Connection Setup
Below is a diagram showing the connection setup:

![{5802C41E-B0D1-43ED-A2B7-9B83F70A6C26}](https://github.com/user-attachments/assets/1f579574-5384-4dbb-9df6-c0973ae0af26)

This table provides a detailed overview of the devices connected to the router along with their respective ports, device types, and descriptions.
| Switch Port | Device Type     | Description        | Image                                |
|-------------|-----------------|--------------------|--------------------------------------|
| 0/1/1       | IP Phone        | Cisco IP Phone     | <img src="https://github.com/user-attachments/assets/86502828-cd0f-484c-916d-636870ab9a11" width="150" height="100"> |
| 0/1/3       | IP Camera       | Security Camera    | <img src="https://github.com/user-attachments/assets/69434466-979c-4488-8c11-e1983d3d108b" width="150" height="100"> |
| 0/1/5       | Access Point    | Wireless AP        | <img src="https://github.com/user-attachments/assets/58fbc216-ae27-401b-891d-1239e80b4a95" width="150" height="100"> |
| 0/1/7       | PC              | UDP Cable to PC    | <img src="https://github.com/user-attachments/assets/4f45d0d8-6544-4692-a042-7e89f30f1350" width="150" height="100"> |
| Console     | Console Cable   | Console Cable to PC| <img src="https://github.com/user-attachments/assets/d130f8b7-338d-462f-86c1-c9cf659e95d7" width="150" height="100"> |


## 🌐 Task 2 - Change your Windows PC Ethernet IP manually
`Win + R` to open run command and enter `ncpa.cpl` then enter <br><br>
![{86C5C063-7B66-48D0-9447-3880105168E0}](https://github.com/user-attachments/assets/f62c64ef-285d-4615-8e09-1ea5ed1fc643)

Click `Ethernet > Properties > Internet Protocol Version 4 (TCP/IPv4)` <br> <br>
`IP address: 10.28.1.10` <br>
`Subnet mask: 255.255.255.0` <br>
`Default gateway: 10.28.1.1` <br> <br>
![{8C145EC3-58B3-4CC6-B4C7-BE4006522C41}](https://github.com/user-attachments/assets/ac2f22e3-defc-4f2e-9bc0-9df24f51b7c4)

## 📱 Task 3 - Download Linphone
**For Android Devices:** <br><br>
[Linphone for Android](https://play.google.com/store/apps/details?id=org.linphone&hl=en)<br><br>
<img src=https://github.com/user-attachments/assets/d936482b-eeca-4a81-8acc-c89b936d89a7 height=700>

**For Apple/IOS Devices:**<br><br>
[Linphone for Apple](https://apps.apple.com/us/app/linphone/id360065638)<br><br>
<img src=https://github.com/user-attachments/assets/6565a602-1bdc-4336-8c05-ce7457b8d31f height=700>

---
Proceed to [**Take Home Lab Configuration**](https://github.com/yyynnot/Take-Home-Lab/wiki#%EF%B8%8F-task-1-setup--cable-management)

