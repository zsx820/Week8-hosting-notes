# Campus Stationery: security checklist

| # | Check | Done? | Evidence |
|---|---|---|---|
| 1 | Firewall on; Python allowed on Private networks only | ✅ | design/firewall-python.png |
| 2 | Server stopped (Ctrl+C) when not in use | ✅ | Ctrl+C at 20:4x |
| 3 | Served folder holds only website files | ✅ | Only html, css, js, design notes and images; no passwords, backups or test pages |
| 4 | Account type checked: Administrator | ✅ | netplwiz shows Administrators |
| 5 | Repository visibility and collaborators checked | ✅ | Public, only me as collaborator |
| 6 | Strong passphrase on my Git account, not reused | ✅ | 16 chars, unique, no personal info |
| 7 | OS and browser updates current | ✅ | Edge 159.0.4402.55 up to date; Windows Update checked |
| 8 | Log read: the scan from my phone found | ✅ | design/server-log.png |
| 9 | Secret found in .git history | ✅ | commit "Add notes" (9c5c620) |
| 10 | A real site would need HTTPS | ✅ | Log shows TLS handshake (\x16\x03\x01); HTTP sends card numbers and passwords in plain text |

## Notes
Step 3: hotspot "OnePlus Ace 6 Ultra f8we" is set to Public network
(公用网络). Windows defaults new networks such as hotspots to Public.
