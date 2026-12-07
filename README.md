# Wazuh RDP Brute Force Detection and Active Response

## Project Overview

This project demonstrates how to detect and automatically respond to Remote Desktop Protocol (RDP) brute-force attempts using Wazuh SIEM.

The lab uses Wazuh Active Response and Windows Defender Firewall to detect repeated failed login attempts and block suspicious source IP addresses.

It also demonstrates automatic firewall rollback after a configured timeout.

## Objectives

- Monitor Windows RDP authentication failures.
- Detect repeated failed login attempts.
- Generate custom Wazuh security alerts.
- Configure automated firewall blocking.
- Verify active response execution.
- Automatically remove temporary firewall blocks.

## Lab Architecture

| Component | Technology |
|---|---|
| SIEM | Wazuh Manager |
| Target machine | Windows Endpoint |
| Attacker machine | Ubuntu / Kali Linux |
| Attack simulation | THC-Hydra |
| Firewall | Windows Defender Firewall |
| Active Response | Wazuh + Netsh |
| RDP Port | TCP 3389 |

## Detection Workflow

1. An RDP authentication failure occurs on the Windows endpoint.
2. Windows Security logs record Event ID 4625.
3. Wazuh Agent forwards the security event to Wazuh Manager.
4. Wazuh detects failed login activity.
5. Custom correlation rule 100900 detects repeated failures.
6. Wazuh Active Response triggers firewall blocking.
7. The suspicious source IP is temporarily blocked.
8. After 300 seconds, the configured rollback removes the block.

## Wazuh Detection Configuration

### Custom Rule

File:

`/var/ossec/etc/rules/local_rules.xml`

Example rule from the lab:

```xml
<group name="RDP,">
  <rule id="100900" level="10" frequency="3" timeframe="120">
    <if_matched_sid>6122</if_matched_sid>
    <description>
      Windows RDP brute force attack detected
    </description>
  </rule>
</group>
```

This example is intended to detect three matching events within 120 seconds.

Verify the parent rule ID and source-IP correlation behavior against your installed Wazuh version before deployment.

### Active Response Configuration

File:

`/var/ossec/etc/ossec.conf`

The lab configures an active response command named `netsh`, associated with custom rule 100900.

The response is configured for local execution on the Windows endpoint.

The timeout is configured to 300 seconds.

**Important:** Verify that the Windows active-response executable or script correctly implements the Wazuh add/delete response protocol and the intended firewall rules. Do not assume that simply renaming or invoking the Windows netsh executable provides this integration.

## Lab Implementation Steps

1. Identify Windows target and attacker IP addresses.
2. Configure and verify RDP access.
3. Verify Windows Security Event ID 4625.
4. Confirm failed-login events in Wazuh.
5. Prepare the isolated attack-simulation environment.
6. Configure the Wazuh active-response command.
7. Create custom detection rule 100900.
8. Restart and validate Wazuh Manager.
9. Perform an authorized RDP attack simulation.
10. Verify firewall blocking.
11. Configure the 300-second rollback.
12. Verify automatic firewall rule removal.

## Verification

The following evidence should be collected:

- Wazuh Dashboard showing failed-login alerts.
- Custom rule 100900 alert.
- Active Response execution event.
- Windows Defender Firewall block rule.
- Successful rollback after five minutes.

## Troubleshooting

| Issue | Recommended check |
|---|---|
| No failed-login alerts | Check Windows Security auditing and Wazuh Agent logs |
| Custom rule not triggering | Verify parent rule ID and correlation settings |
| Manager fails to restart | Validate XML configuration |
| Firewall block not created | Check active-response execution and logs |
| Rollback not working | Verify timeout configuration and delete action |

## Security Considerations

- Perform testing only in an isolated lab environment.
- Use systems and accounts you own or are authorized to test.
- Never expose RDP directly to the public internet for this experiment.
- Use temporary test credentials.
- Verify firewall recovery before ending the lab.

## Project Documentation

See the complete implementation guide:

`documentation/wazuh-rdp-active-response-guide.pdf`

## Technologies Used

- Wazuh SIEM
- Windows Security Event Logs
- Windows Defender Firewall
- Ubuntu / Kali Linux
- THC-Hydra
- Netsh
- XML configuration

**Project:** Wazuh RDP Brute Force Detection and Automated Active Response
