# windows-server-folder-redirection-lab
utomated user folder redirection (Documents) using Windows Server 2022 Group Policy, hidden SMB shares, and isolated NTFS permissions.
# Active Directory & Group Policy: Automated Folder Redirection

## 📌 Project Overview
This home lab demonstrates how to configure **Group Policy Folder Redirection** on **Windows Server 2022 (`DC01`)** to automatically redirect domain users' personal **Documents** folders to a centralized, hidden SMB network share with isolated NTFS permissions.

### 🛠️ Lab Environment & Technologies
* **Virtualization:** VMware Workstation
* **Domain Controller:** Windows Server 2022 (`DC01.corp.local`)
* **Client Workstation:** Windows 10 Pro x64 (Domain-joined to `corp.local`)
* **Roles & Tools:** Active Directory Domain Services (AD DS), Group Policy Management Console (`gpmc.msc`), SMB File Shares, NTFS ACLs, PowerShell

---

## 📂 Step 1: Creating a Hidden SMB Share & NTFS ACLs on `DC01`
Created `C:\RedirectedFolders`, shared it as a hidden administrative share (`RedirectedFolders$`), and applied Microsoft-recommended NTFS permissions so users automatically generate their own personal subfolder while preventing cross-user access:

```powershell
# Create directory and hidden SMB share
New-Item -Path "C:\RedirectedFolders" -ItemType Directory
New-SmbShare -Name "RedirectedFolders\$" -Path "C:\RedirectedFolders" -FullAccess "Authenticated Users"

# Apply isolated NTFS permissions (CREATOR OWNER + This Folder Only for Authenticated Users)
\$Acl = Get-Acl "C:\RedirectedFolders"
\$Acl.SetAccessRuleProtection(true, false)

\$AdminRule = New-Object System.Security.AccessControl.FileSystemAccessRule("Administrators", "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow")
\$SystemRule = New-Object System.Security.AccessControl.FileSystemAccessRule("SYSTEM", "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow")
\$CreatorRule = New-Object System.Security.AccessControl.FileSystemAccessRule("CREATOR OWNER", "FullControl", "ContainerInherit,ObjectInherit", "InheritOnly", "Allow")
\$UserRule = New-Object System.Security.AccessControl.FileSystemAccessRule("Authenticated Users", "CreateDirectories,AppendData,ReadPermissions,ExecuteFile", "None", "None", "Allow")

Acl.AddAccessRule(AdminRule)
Acl.AddAccessRule(SystemRule)
Acl.AddAccessRule(CreatorRule)
Acl.AddAccessRule(UserRule)
Set-Acl "C:\RedirectedFolders" \$Acl
```

---

## ⚙️ Step 2: Configuring the Folder Redirection GPO
1. Created and linked a new GPO named **`Folder Redirection`** to `corp.local` in **Group Policy Management (`gpmc.msc`)**.
2. Edited **User Configuration > Policies > Windows Settings > Folder Redirection > Documents**:
   * **Setting:** `Basic - Redirect everyone's folder to the same location`
   * **Target folder location:** `Create a folder for each user under the root path`
   * **Root Path:** `\\DC01\RedirectedFolders$`
   * **Settings tab:** Unchecked *Grant the user exclusive rights to Documents* to preserve administrative backup and recovery access.

![GPO Folder Redirection Configuration](03-gpo-folder-redirection.png)

---

## ✅ Step 3: Client & Server Verification
1. Signed into the domain-joined Windows 10 workstation as **`CORP\jdoe`**, ran `gpupdate /force`, and performed a user logoff/logon (`shutdown /l`) to trigger client-side folder redirection.
2. Verified under **File Explorer > This PC > Documents > Properties > Location** that the target path updated to **`\\DC01\RedirectedFolders$\jdoe\Documents`**.

![Windows 10 Documents Location Properties](01-windows10-location-properties.png)

3. Created a test file (`test-redirect.txt`) inside **Documents** on Windows 10 and confirmed it saved directly inside **`C:\RedirectedFolders\jdoe\Documents`** on `DC01`.

![Redirected File Verified on Windows Server 2022](02-server-redirected-file.png)

---

## 🐛 Key Takeaways
* **Logon Trigger Required:** Unlike drive mappings, Folder Redirection policies are processed during user logon—requiring a sign-out/sign-in (`shutdown /l`) after running `gpupdate /force`.
* **Administrative Access Best Practice:** Disabling *Grant the user exclusive rights* ensures Domain Admins can still audit, back up, or restore user files without taking manual NTFS ownership.
