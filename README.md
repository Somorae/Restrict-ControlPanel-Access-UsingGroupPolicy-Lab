## 🎬 Watch Me Build This Lab!
https://www.loom.com/share/e7730005a6ce45beb8667c895e77699b

# 🔒 Restrict Control Panel Access Using Group Policy Management 

## 🎯 Objective
This lab documents the process of restricting unauthorized users from accessing the **Control Panel and PC settings** using **Group Policy Management** in an **Active Directory** environment. The goal is to demonstrate how Group Policy can be used to enforce user-level security controls.


## 🛠️ Tools Used
- **AWS Virtual Machine (Windows Server)**
- **Server Manager**
- **Group Policy Management Console (GPMC)**
- **Active Directory Domain Environment**
- **Windows Desktop (Test User Account)**


## 🧩 Lab Steps

### 💻 Environment Access
- Log into your **AWS virtual machine**.
- Use the Windows search bar and select **Server Manager**.
- Close the initial pop-up window.

### ⚙️ Group Policy Management Access
- In **Server Manager**, click **Tools**.
- Select **Group Policy Management** from the dropdown menu.

### 🧾 GPO Creation
- In the left panel, navigate to your domain (e.g., **school.local**).
- Expand **Group Policy Objects**.
- Right-click and select **New**.
- Name the GPO **`Security User Restrict Control Panel`**.
- Click **OK**.

### ✏️ GPO Configuration
- Right-click the newly created GPO and select **Edit**.
- Navigate to:  
  **User Configuration → Policies → Administrative Templates → Control Panel**
- Locate **Prohibit access to Control Panel and PC settings**.
- Double-click the policy and select **Enabled**.
- Click **Apply**, then **OK**.

### 🔗 GPO Linking
- Navigate back to the previously created **Organizational Unit (OU)**.
- Right-click the **standard_user** OU.
- Select **Link an existing GPO**.
- Choose **Security User Restrict Control Panel**.
- Click **OK**.

### 🔍 Policy Verification
- Log out of the **administrator** account.
- Log in using the **restricted user account**.
- Attempt to access the **Control Panel** and confirm access is denied.
- Download and install the **desktop remote application**.
- Attempt to connect using the restricted user credentials.
- Confirm that access is denied.


## ✅ Outcome
- Successfully created and configured a Group Policy Object (GPO).
- Restricted user access to the Control Panel and PC settings.
- Applied and linked GPOs to specific Organizational Units.
- Verified policy enforcement using a standard user account.
- Demonstrated practical use of Group Policy for endpoint security and user access control.
