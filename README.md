#  File Sharing, Permission Configuration and Drive Mapping on Windows Server 2022

This section demonstrates how a shared folder was created and configured using **File and Storage Services**, including **share permissions** and mapping the drive, to control user access in an Active Directory environment.

---

##  Step-by-Step Implementation

### Step 1: Open File and Storage Services
- Opened **Server Manager**
- Navigated to **File and Storage Services → Shares**
- Right-clicked and selected **New Share**

<img src="https://imgur.com/YDdujT8.png" height="70%" width="70%"/>

---

### Step 2: Select Share Profile
- Selected **SMB Share – Quick**

<img src="https://imgur.com/wmcbxPN.png" height="70%" width="70%"/>

---

### Step 3: Select Server
- Selected the server **SG-DC-01** as the file server

<img src="https://imgur.com/brpa0cY.png" height="70%" width="70%"/>

---

### Step 4: Specify Share Name
- Entered the share name: **Info Tech**

<img src="https://imgur.com/RZtBIE8.png" height="70%" width="70%"/>

---

### Step 5: Customize Share Permissions
- Chose to **Customize permissions** during share setup

<img src="https://imgur.com/Lo9TcLq.png" height="70%" width="70%"/>

---

### Step 6: Configure Share Permissions
- Configured permissions to allow access only for:
  - Administrators
  - Authorized users

<img src="https://imgur.com/8fJVyBo.png" height="70%" width="70%"/>

---

### Step 7: Complete Share Creation

- Completed the share creation process successfully

<img src="https://imgur.com/VINdIBH.png" height="70%" width="70%"/>

---

### Step 8: Shared Folder Location
- The shared folder was created at: **C:\Shares\Info Tech**

<img src="https://imgur.com/w7TRaxd.png" height="70%" width="70%"/>

---

### Step 9: Open Folder Properties
- Right-clicked the **Info Tech** folder
- Opened **Properties**
- Navigated to the **Security** tab

<img src="https://imgur.com/uyfDAyb.png" height="70%" width="70%"/>

---

### Step 10: Add User to Security Permissions
- Clicked **Edit**
- Selected **Add** to add a new user

<img src="https://imgur.com/JWbSsmS.png" height="70%" width="70%"/>

---

### Step 11: Select User
- Entered user name

<img src="https://imgur.com/JoHfCXU.png" height="70%" width="70%"/>

---

### Step 12: Confirm User Added
- User was successfully added to the security list

<img src="https://imgur.com/Bhxx542.png" height="70%" width="70%"/>

---

### Step 13: Configure Sharing Settings
- Navigated to the **Sharing** tab
- Clicked **Share**

<img src="https://imgur.com/WxiyczZ.png" height="70%" width="70%"/>

---

### Step 14: Assign User Access Level
- Granted the new user **Read/Write** access to the shared folder
- Applied and saved the settings

<img src="https://imgur.com/DBMfoYo.png" height="70%" width="70%"/>

---

### Step 15: Test Access from Client as Domain User
- Logged into a Windows client PC using the domain account: **Kaung Myat**

<img src="https://imgur.com/Flai0k6.png" height="70%" width="70%"/>

---

### Step 16: Verify Network Connectivity 
- Opened **Command Prompt**
- Typed: `ping minsithu.com`
- Verified successful reply from domain controller


<img src="https://imgur.com/KHeKuKq.png" height="70%" width="70%"/>

---

### Step 17: Access Shared Folder via UNC Path
- Opened **File Explorer**
- Typed in the address bar: `\\SG-DC-01\Info Tech`

<img src="https://imgur.com/U3ItYZp.png" height="70%" width="70%"/>

---

### Step 18: Confirm Successful Access
- Successfully accessed the shared folder contents

<img src="https://imgur.com/mTv66gy.png" height="70%" width="70%"/>

---

### Step 19: Map Network Drive
- Right-clicked **This PC** in File Explorer
- Selected **Map network drive**

<img src="https://imgur.com/Tloqluz.png" height="70%" width="70%"/>

---

### Step 20: Configure Drive Mapping
- Chose drive letter: **Z:**
- Entered folder path: `\\SG-DC-01\Info Tech`
- Checked **Reconnect at sign-in** for persistent mapping
- Clicked **Finish**

<img src="https://imgur.com/twNHs8m.png" height="70%" width="70%"/>

---

### Step 21: Verify Drive Mapping
- Confirmed the **Z:** drive appeared in **This PC** with correct folder contents

<img src="https://imgur.com/zwPc3NY.png" height="70%" width="70%"/>

---

### Step 22: Confirm Mapping with Command Line
- Opened **Command Prompt**
- Typed: `net use`
- Verified **Z:** drive was listed with correct network path: `\\SG-DC-01\Info Tech`

<img src="https://imgur.com/f6F3Xni.png" height="70%" width="70%"/>

---


