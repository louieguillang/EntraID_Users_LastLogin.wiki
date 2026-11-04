# Export Microsoft Entra ID User Last Login Timestamps

This guide provides a production-ready PowerShell script using the **Microsoft.Graph** PowerShell SDK to retrieve and export user account details and sign-in activity (interactive and non-interactive) to a CSV report.

---

## 1. Prerequisites and Licensing

Before running the script, ensure your tenant and environment meet the following requirements:

* **Licensing Requirement:** Accessing the `signInActivity` resource requires a **Microsoft Entra ID P1 or P2** (formerly Azure AD P1/P2) license in your tenant.

* **Required Graph Permissions:**

  * Delegated (Interactive): `AuditLog.Read.All`, `User.Read.All`

  * Application (Unattended / Service Principal): `AuditLog.Read.All`, `User.Read.All`

* **PowerShell Modules:** The script relies on the modern `Microsoft.Graph` module (specifically `Microsoft.Graph.Authentication` and `Microsoft.Graph.Users`).