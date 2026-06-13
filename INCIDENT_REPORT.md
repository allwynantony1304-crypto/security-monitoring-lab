# INCIDENT REPORT

## Incident Title

Suspicious User Creation

## Incident Summary

A new user account was created on the Kali Linux endpoint. The activity was successfully detected by the Wazuh SIEM platform.

## Timeline

| Time         | Event                                   |
| ------------ | --------------------------------------- |
| 12 June 2026 | User account creation detected          |
| 12 June 2026 | Wazuh generated an alert                |
| 12 June 2026 | Security analyst investigated the alert |

## Evidence

* Wazuh Alert Screenshot
* Agent Name: Kali Linux
* Event Type: User Creation
* User Created: securitytest

## Root Cause

The adduser command was executed on the monitored endpoint.

## Impact

Unauthorized account creation could allow attackers to gain persistent access to the system.

## Recommendations

1. Restrict account creation privileges.
2. Monitor privileged commands.
3. Review new accounts regularly.
4. Enable critical alert notifications.

## Conclusion

The Security Operations Center successfully detected and investigated the user creation event.
