# PoliGuard User Guide 📝

Welcome to the **PoliGuard User Guide**! This page will walk you through installation, setup, and everyday usage so you can get the most out of PoliGuard’s protection features.

---

## 1. Installation

1. Download the latest release from the [Releases](#) page.  
2. Extract the folder anywhere you like on your system.  
3. Run `PoliGuard.exe` as administrator.  

> ⚠️ **Tip:** Some antivirus programs may flag PoliGuard because it modifies firewall settings. Make sure to allow it if prompted.

---

## 2. First Launch

When you open PoliGuard for the first time:

- You will see the **Active Connections** list. This shows all current network connections.  
- The **Realtime Protection** toggle is off by default. Turn it on to start monitoring.  
- Check the **Blocked IPs** tab to see which addresses PoliGuard is currently blocking.  

---

## 3. Managing Firewall Rules

PoliGuard lets you block or allow specific IPs easily:

1. Go to the **Firewall Rules** tab.  
2. Click **Add IP** to block an address.  
3. To remove a block, select the IP and click **Remove**.  
4. Use the **Filter** option to see only PoliGuard-managed rules.  

---

## 4. Using MD5 Hash Scanning

PoliGuard uses MD5 hashes to detect known threats:

1. Navigate to the **MD5 Scanner** tab.  
2. Select the file or folder you want to scan.  
3. Click **Scan** – PoliGuard will compare against its database.  
4. Files that match known malicious hashes will be flagged for review.  

> 💡 You can update or expand the MD5 database for more coverage.

---

## 5. Realtime Protection

Realtime Protection keeps your system safe automatically:

- Monitors new files and network activity continuously.  
- Automatically blocks IPs or files that match your rules.  
- You can pause or resume protection at any time using the toggle.  

---

## 6. Tips & Best Practices

- Always run PoliGuard as administrator for full functionality.  
- Regularly update your MD5 hash database.  
- Review your firewall rules periodically.  
- For large scans, ensure your system has enough free memory and CPU resources.  

---

## 7. Troubleshooting

- **PoliGuard won’t start** – Check that you have administrator privileges.  
- **Some IPs aren’t blocking** – Ensure they’re added under the correct firewall tab.  
- **Realtime Protection not triggering** – Make sure the toggle is turned on and no antivirus is interfering.  

For more issues, see the [FAQ](#faq) or open a GitHub issue.

---

## 8. Next Steps

After reading this guide, you can explore:

- **Firewall Rules** – Detailed page on managing IPs.  
- **MD5 Database** – Guide on updating and maintaining hashes.  
- **Developer Notes** – For contributors or advanced users.  

---

This guide ensures PoliGuard is set up correctly and that you’re ready to start protecting your system! 🛡️