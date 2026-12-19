# Secure File Server with Windows Server, Active Directory and NTFS

A file server lab that combines **SMB shares**, **NTFS permissions** and **Access-Based Enumeration (ABE)**, applying the **principle of least privilege** in an Active Directory domain.

> Academic project, Master Professionnel Expert Réseaux, ISIMa (Institut Supérieur d'Informatique de Mahdia). The lab was built in virtual machines that have since been deleted, so this repository keeps the documentation and screenshots.

## Objectives

- Install the File Server role.
- Create SMB shares.
- Control access with share permissions and NTFS permissions.
- Apply the principle of least privilege.
- Use Access-Based Enumeration so users only see what they may open.

## Architecture

Three virtual machines, to reproduce a realistic infrastructure and avoid stacking critical services on one machine:

| VM | Role | IP address |
|---|---|---|
| VM1 | Domain controller (Active Directory), domain `work.local` | 192.168.56.10 |
| VM2 | File server (`FS`), joined to the domain | 192.168.56.20 |
| VM3 | Client machine used for access tests | n/a |

Separating roles improves security, makes services easier to manage and makes user-access tests clearer.

## Implementation

### 1. Domain controller

- Assigned a static IP address.
- Installed the **AD DS** role and created a new forest and domain, `work.local`.
- Created two security groups, `GRP_Docs_Read` and `GRP_Docs_Edit`, and two users: `martin` (member of the read group) and `bob` (member of the edit group).

### 2. File server

- Assigned a static IP address and set the DNS server to the domain controller.
- Joined the server to the `work.local` domain.
- Installed the **File and Storage Services** role.
- Created the folder structure and shared the parent folder as `Shares`:

```
C:\SHARES
├── Docs
└── RH
```

### 3. Permissions

**Share permissions** on `Shares` were kept broad (Administrator and Domain Users), so that the real restrictions are applied at NTFS level.

**NTFS permissions** (inheritance disabled on each folder):

| Folder | Principal | Access |
|---|---|---|
| `Docs` | SYSTEM, Administrators, `GRP_Docs_Edit` | Full control |
| `Docs` | `GRP_Docs_Read` | Read and execute |
| `RH` | SYSTEM, Administrators, `GRP_Docs_Edit` | Full control |

When share and NTFS permissions differ, the most restrictive one applies. This is why filtering at NTFS level is enough.

### 4. Access-Based Enumeration

ABE was enabled on the `Shares` share. Users no longer see folders they have no right to open, which avoids revealing that sensitive folders such as `RH` exist.

## Tests from the client machine

| User | Group | What they see in `Shares` |
|---|---|---|
| `bob` | `GRP_Docs_Edit` | `Docs` and `RH` (full control) |
| `martin` | `GRP_Docs_Read` | `Docs` only (read access); `RH` is hidden thanks to ABE |

## Principle of least privilege

Each user receives only the rights needed for their tasks, and nothing more. Here, read-only users get read access to `Docs`, and sensitive HR content is hidden from anyone not in the edit group.

## Possible improvements

- Give the edit group **Modify** instead of **Full control**, which would follow least privilege more closely.
- Create a dedicated HR group for the `RH` folder instead of reusing the edit group.
- Add auditing to log access to sensitive folders.
- Manage permissions with PowerShell for repeatability.

## Repository contents

```
README.md
docs/        presentation (PDF)
screenshots/ AD groups, share and NTFS permissions, client tests
```

## Author

**Khaoula Lamine, Master student in Computer Engineering: Networks Expert**
