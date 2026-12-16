# 🛡️ Blue Team Drill — Impossible Travel

> ⚠️ **SIMULATED / LAB ENVIRONMENT**
> This investigation uses fictional Entra ID sign-in and telemetry data created for Blue Team/SOC training.

## 🎯 Objective

Investigate a simulated **Impossible Travel** detection where the same user appears to authenticate from geographically distant locations within a short period.

The investigation focused on determining whether the activity could be explained by legitimate VPN/proxy usage or whether the evidence was consistent with potentially compromised authentication/session activity.

---

## 📋 Simulated Entra Sign-in Logs

| # | Timestamp        | User                                          | App               | IP           | Location      | Risk Detection                | Result  | MFA Status        | Device              |
| - | ---------------- | --------------------------------------------- | ----------------- | ------------ | ------------- | ----------------------------- | ------- | ----------------- | ------------------- |
| 1 | 2026-09-18 08:15 | [priya@lab.example](mailto:priya@lab.example) | Microsoft 365     | 10.20.10.15  | Mumbai, IN    | None                          | Success | MFA satisfied     | Windows 11 / Edge   |
| 2 | 2026-09-18 09:00 | [arjun@lab.example](mailto:arjun@lab.example) | Microsoft 365     | 103.82.14.51 | Mumbai, IN    | None                          | Success | MFA satisfied     | Windows 11 / Chrome |
| 3 | 2026-09-18 09:07 | [neha@lab.example](mailto:neha@lab.example)   | Teams             | 10.20.10.27  | Pune, IN      | None                          | Success | MFA satisfied     | Windows 11 / Edge   |
| 4 | 2026-09-18 09:18 | [arjun@lab.example](mailto:arjun@lab.example) | SharePoint Online | 103.82.14.51 | Mumbai, IN    | None                          | Success | MFA satisfied     | Windows 11 / Chrome |
| 5 | 2026-09-18 09:40 | [arjun@lab.example](mailto:arjun@lab.example) | Microsoft 365     | 177.54.91.20 | São Paulo, BR | Impossible travel             | Success | Already satisfied | Unknown             |
| 6 | 2026-09-18 09:42 | [arjun@lab.example](mailto:arjun@lab.example) | Microsoft Graph   | 177.54.91.20 | São Paulo, BR | Unfamiliar sign-in properties | Success | Already satisfied | Unknown             |
| 7 | 2026-09-18 10:05 | [priya@lab.example](mailto:priya@lab.example) | Microsoft 365     | 49.36.18.44  | Pune, IN      | Unfamiliar sign-in properties | Success | MFA required      | Android             |
| 8 | 2026-09-18 10:11 | [neha@lab.example](mailto:neha@lab.example)   | Microsoft 365     | 10.20.10.27  | Pune, IN      | None                          | Success | MFA satisfied     | Windows 11 / Edge   |
| 9 | 2026-09-18 10:20 | [arjun@lab.example](mailto:arjun@lab.example) | Microsoft Teams   | 103.82.14.51 | Mumbai, IN    | None                          | Success | MFA satisfied     | Windows 11 / Chrome |

---

## 🌐 Simulated Network Intelligence

| IP           | ASN / Network        | Classification                 |
| ------------ | -------------------- | ------------------------------ |
| 103.82.14.51 | ExampleNet India     | Residential ISP                |
| 177.54.91.20 | ExampleCloud BR      | Cloud/Proxy-associated network |
| 49.36.18.44  | ExampleMobile IN     | Mobile carrier                 |
| 10.20.10.27  | Internal-Lab-Network | Private/internal               |

---

## 🔎 Additional Simulated Telemetry

| Timestamp | User                                          | Activity                                              | Client  | IP           | Device  | Result  |
| --------- | --------------------------------------------- | ----------------------------------------------------- | ------- | ------------ | ------- | ------- |
| 09:43     | [arjun@lab.example](mailto:arjun@lab.example) | Microsoft Graph: Read user profile + group membership | CLI/API | 177.54.91.20 | Unknown | Success |
| 09:45     | [arjun@lab.example](mailto:arjun@lab.example) | Microsoft Graph: Read mailbox metadata                | CLI/API | 177.54.91.20 | Unknown | Success |

---

## 🧠 Investigation Approach

The investigation followed:

**WHO → HOW → WHERE → WHAT → DEVICE → BEFORE → AFTER → WHY**

### WHO

The account under investigation was:

`arjun@lab.example`

### WHERE

The user was successfully observed from:

`Mumbai, IN — 09:00`

and later:

`São Paulo, BR — 09:40`

The time difference between the two sign-ins was **40 minutes**.

### HOW

The São Paulo sign-in showed:

`MFA Status: Already satisfied`

This does not by itself prove MFA bypass or token theft. It indicates that a fresh MFA challenge was not required for that authentication event.

### WHAT

The activity involved:

`Microsoft 365 → Microsoft Graph`

Additional simulated Graph telemetry showed requests involving:

* User profile and group membership
* Mailbox metadata

This provided additional behavioral context after authentication.

### DEVICE

The earlier Mumbai activity was associated with:

`Windows 11 / Chrome`

The São Paulo activity was associated with:

`Unknown`

The device change therefore became an additional investigation signal.

### BEFORE

Before the São Paulo event:

`09:00 — Microsoft 365 — Mumbai`

`09:18 — SharePoint Online — Mumbai`

### AFTER

After the São Paulo event:

`09:42 — Microsoft Graph — São Paulo`

`09:43 — Group membership/profile access`

`09:45 — Mailbox metadata access`

`10:20 — Microsoft Teams — Mumbai`

### WHY

The combination of:

* 40-minute geographic separation
* Different country
* Cloud/proxy-associated network
* Unknown device
* MFA already satisfied
* Subsequent Graph activity
* Group membership access
* Mailbox metadata access
* Return to the previously observed Mumbai environment

made the activity **investigation-worthy**.

A VPN or proxy could potentially explain the apparent geographic change, so the location anomaly alone was not treated as proof of compromise.

---

## 🎯 Final Investigation Finding

| Timestamp        | User                                          | Location 1 → Location 2    | Time Delta | MFA Status        | Was it legit? Yes/No + Why?                                                                                                                                                                                                                                                                                                                                                                                            |
| ---------------- | --------------------------------------------- | -------------------------- | ---------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-09-18 09:40 | [arjun@lab.example](mailto:arjun@lab.example) | Mumbai, IN → São Paulo, BR | 40 minutes | Already satisfied | **No — In this simulated lab, the event is treated as not legitimate because the 40-minute location change was accompanied by an unknown device, a cloud/proxy-associated IP, already-satisfied MFA, and subsequent Graph activity involving group membership and mailbox metadata. A VPN/proxy could explain the location, so the conclusion is based on the combined evidence rather than Impossible Travel alone.** |

---

## 🧩 SOC Takeaway

An **Impossible Travel** alert is a starting point, not the final answer.

A stronger investigation asks:

> **Could the location be explained?**
> **Was the device expected?**
> **Was fresh MFA performed?**
> **What happened immediately after authentication?**
> **What resources did the session access?**

### Investigation Chain

```text
Mumbai Sign-in
      ↓
40-minute location jump
      ↓
São Paulo + Unknown Device
      ↓
MFA Already Satisfied
      ↓
Microsoft Graph
      ↓
Group Membership Access
      ↓
Mailbox Metadata Access
      ↓
Return to Mumbai
      ↓
Investigate Potential Session/Account Compromise
```

## ⚠️ Analyst Note

Impossible Travel, unfamiliar locations, proxy networks, or satisfied MFA should not individually be treated as proof of compromise.

The objectiv
