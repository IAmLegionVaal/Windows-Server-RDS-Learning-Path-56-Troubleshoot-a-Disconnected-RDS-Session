# Windows Server RDS Learning Path 56 — Troubleshoot a Disconnected RDS Session

**Level:** Expert · **Module:** 56/70

## Goal
Diagnose sessions that remain disconnected, fail to reconnect or continue consuming resources.

## Workflow
1. Identify user, Session Host, session ID, state and idle time.
2. Confirm the collection's disconnected-session limits.
3. Check Broker redirection and that the same user identity is used.
4. Review Session Host processes and profile state without opening user data.
5. Attempt reconnection from the original client.
6. Message the user before any administrative logoff.
7. Review session lifecycle events and document the result.

```powershell
quser.exe
Get-RDUserSession -ConnectionBroker 'RDS01.corp.lab'
Get-Process -IncludeUserName | Sort-Object UserName,CPU -Descending
Get-WinEvent -LogName 'Microsoft-Windows-TerminalServices-LocalSessionManager/Operational' -MaxEvents 100
```

## Evidence
Store session inventory, policy state, reconnection result, resource use, event timeline and any administrative action under `evidence/`.

## Troubleshooting
If Broker and Session Host disagree, validate Broker health and collection membership. A profile lock or app hang may keep a session alive.

## Security
Do not inspect user files or terminate an unidentified session. Record operator, reason and timestamp.

## Rollback
Reconnect or recreate only disposable sessions after preserving evidence.

## Next
`Windows-Server-RDS-Learning-Path-57-Troubleshoot-RemoteApp-Launch-Failures`
