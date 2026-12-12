<!-- Source: this file is kept in Payna's internal repository (docs/licensing/); the copy in the public releases repository is taken from there. Do not edit it here. -->
# Payna Meeting Note: IT administrator guide (enterprise licence)

[Türkçe](bt-yoneticisi-rehberi.md) | **English**

This guide is for IT administrators who deploy the Payna Meeting Note enterprise licence to company computers.

> **Inform your employees; your organisation is the data controller.** [Section 4](#4-data-that-is-sent) lists what a computer sends when the licence is activated and renewed. Employees see the same information in the app's Licence tab and in the privacy policy.

## 1. Two kinds of code

| | Hybrid code | Offline code |
| --- | --- | --- |
| Internet | Needed once to activate, then now and then to renew | Never needed |
| Seat counting | Done by Payna's licence server | Not counted |
| Changes (seats, term, features) | No new code; computers pick them up by themselves | A new code is needed |
| For | Company networks that can reach the internet | Closed networks and networks that cannot reach the licence server |

Payna tells you which kind you received. If you need an offline code, ask Payna.

## 2. Deploying through the registry

Instead of typing the code on every computer, you can deploy it through the Windows registry (Group Policy, Intune, SCCM or a script).

| Setting | Value |
| --- | --- |
| Key | `HKEY_LOCAL_MACHINE\Software\Policies\Payna\MeetingNote` |
| Value name | `LicenseKey` |
| Type | `REG_SZ` (string) |
| Data | The code from Payna (`PAYNA1-…`), one line |

Example (as administrator):
```powershell
reg add "HKLM\Software\Policies\Payna\MeetingNote" /v LicenseKey /t REG_SZ /d "<code>" /f
```

- The same path is also read under `HKEY_CURRENT_USER` (for per-user deployment).
- Standard users cannot write under `Software\Policies`; under `HKCU` too, the value is written with administrator rights or by Group Policy (Intune and the like).
- **Order:** machine (`HKLM`) first, then user (`HKCU`), then the code the user typed in Settings. The first valid code is used.
- A code set in the registry cannot be removed or released from the app. Delete the value to remove it.
- The app only reads the registry and never writes to it. The code is read when the app starts; restart the app after changing the value.

### Silent activation

- A hybrid code from the registry activates in the background 10–120 seconds after the app starts, without asking the user anything.
- When it activates, the user sees the notification "Enterprise licence activated: <your organisation>". The Licence tab shows a box saying that the IT administrator has set a licence code on this computer.
- Many computers starting at the same time are fine: a computer that hits the rate limit waits a random time and tries again.
- If the code cannot be used (for example all seats are taken, or the code was revoked), a yellow box in the Licence tab gives the reason and asks the user to tell you. If the user has typed a valid code in Settings, that code is used.

> **Warning: if your network cannot reach the licence server, ask Payna for an offline code.**
> While a hybrid code from the registry waits for activation, a code the user typed in Settings does not open either. The Licence tab shows a blue box saying the code is waiting for activation.
> If the company network cannot reach the licence server (for example with PAC/WPAD automatic configuration or a proxy that requires NTLM/Kerberos authentication), every computer stays on the free edition. In that case deploy an offline code through the same registry value.

## 3. Seats

- Each computer takes one seat. Different Windows users on the same computer count as one seat.
- **Allowance:** there is extra room of 10% of the seats (at least 1). With 25 seats, for example, 28 computers can activate. Once the allowance is also full, a new computer gets "all seats are taken".
- A computer that does not reach the licence server for 30 days frees its seat by itself.
- **Replacing a computer:**
  - The user can choose "Release the licence" in the Licence tab. The computer returns to the free edition at once, but the seat stays taken for up to 30 more days.
  - To free the seat at once, send Payna the old computer's **device code**.
  - **A computer licensed through the registry:** even if Payna frees its seat, the app activates again by itself at the next check (within 24 hours) while the registry value is there. To take the computer out for good, also delete its `LicenseKey` value.
  - Users' own releases are limited per 30 days (20% of the seats, at least 3). Repeated releases of the same computer while its seat is still taken count once.
- Reinstalling Windows makes the computer a new device. Uninstalling and reinstalling the app does not.
- **Virtual desktops (VDI):** machines cloned from one image count as one device if they carry the same Windows machine id (MachineGuid). Make the id unique after cloning (Sysprep). For desktops that are reset at every session, an offline code fits better.
- **Terminal servers (RDS, Citrix):** all sessions on one server count as one device. How such servers are licensed is not decided yet; ask Payna before using the app there.
- **Protect the code:** every user of a computer can read the code in its registry. Deploy it only to the computers to be licensed. If the seats fill up unexpectedly, ask Payna for a new code; the old one is revoked.
- **Delay:** lowering the seats, shortening the term or revoking the licence takes effect on each computer at its next renewal. On a computer that never goes online this takes at most 30 days.

## 4. Data that is sent

Only a **hybrid code** talks to the licence server. This happens at activation, at background renewal (about once a day), when the user clicks "Verify now", and at "Release the licence".

- **Sent:**
  - the licence code;
  - an irreversible digest of this computer's identity (device digest);
  - the app version;
  - a new random number with every request.
- When the licence is released, the signed verification record this computer received earlier from the server is also sent.
- **Not sent:** meetings, recordings, transcripts and summaries are never sent. Neither are the computer name or the user name.
- **Kept on the server:**
  - for each computer, the device digest, first and last seen times, app version and release history; the record of a computer that has not been seen for 90 days and no longer uses the licence, and release records older than 90 days, are deleted;
  - per device and per day, the internet provider number (ASN) and the number of requests; those older than 30 days are deleted by a daily cleanup;
  - for each request, a short record with the licence number and the time, kept by the infrastructure provider (Cloudflare) for at most 7 days.
- Deleted data may remain in the database's restore backup for up to 30 more days.
- **IP addresses are not stored.** Connection data may be processed briefly by the infrastructure provider (Cloudflare).
- **An offline code** sends none of this. Only Payna's public revocation list is downloaded from GitHub; that is a standard download request, and GitHub sees the computer's IP address.

## 5. Network requirements

| Destination | Port | Purpose |
| --- | --- | --- |
| `lisans.paynayazilim.com.tr` | 443 (HTTPS) | Activating, renewing and releasing a hybrid code |
| `raw.githubusercontent.com` | 443 (HTTPS) | Revocation list (both kinds of code) |

- **Proxy:**
  - Supported: the **manual** Windows proxy setting (Settings > Network & Internet > Proxy > "Manual proxy setup") and the `HTTPS_PROXY` / `NO_PROXY` environment variables.
  - Restart the app after the proxy setting changes.
- **Not supported:**
  - PAC files and "Automatically detect settings" (WPAD);
  - proxies with NTLM / Kerberos (Negotiate) authentication;
  - machine-wide and WinHTTP proxy settings.

  In these environments use an offline code, or allow direct access to the licence server.
- **TLS and SSL inspection:**
  - The connection is verified with Windows' own TLS stack (SChannel) and the Windows certificate store; TLS 1.2 or later is used.
  - If you have a security device that inspects SSL, the connection works as long as its root certificate is in the Windows store (for example deployed through Group Policy).
  - The licence data is also signed by Payna; a device in between cannot change it.
- **Working offline:** an activated computer works for 30 days without reaching the server. In the last 7 days a "Connect to the internet" warning appears. It renews by itself when it is back online; after 30 days it switches to the free edition, and no data is deleted.

## 6. Device code

The Licence tab of every computer shows a short **device code** such as `7F3A-91C2`. Give this code to Payna when you ask for support or want a computer's seat freed. You do not need to send the whole licence code.

## 7. Common situations

| You see | What to do |
| --- | --- |
| "Waiting for activation" (blue box) does not go away | The computer cannot reach `lisans.paynayazilim.com.tr:443`. Check the proxy and firewall (section 5), or ask Payna for an offline code |
| "All seats are taken" | Ask Payna for more seats, or to free computers that are no longer used (with their device codes) |
| "Activation needs an internet connection once" | A hybrid code the user typed could not reach the server. Network problem, or use an offline code |
| The licence suddenly looks expired | The computer's clock may be wrong. Correct the clock, go online and click "Verify now" in the Licence tab |
| "this computer's identity could not be read" | Restart the computer. If it persists, check whether a security setting blocks reading the `HKLM\SOFTWARE\Microsoft\Cryptography` key |

For anything else, contact Payna.
