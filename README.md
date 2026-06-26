# Phishing Incident Response Playbook

**Version:** 1.0  
**Author:** Shahab Haider Minhas  
**Framework:** NIST SP 800-61 Incident Response Lifecycle  
**Scope:** Tier 1 SOC:Phishing Detection and Response  
**Last Updated:** June 2026

---

## Purpose

This playbook provides a structured, repeatable process for Tier 1 SOC analysts responding to phishing incidents. It covers the full incident response lifecycle from initial detection through post-incident review, with clear escalation criteria and decision points at each stage.

Phishing is consistently the most common initial attack vector in enterprise environments. A fast, well-documented response reduces dwell time, limits damage, and provides the evidence needed for post-incident analysis and improvement.

---

## Incident Response Lifecycle

```
DETECTION
    |
    v
TRIAGE
    |
    v
CONTAINMENT
    |
    v
ERADICATION
    |
    v
RECOVERY
    |
    v
POST-INCIDENT REVIEW
```

---

## Phase 1:Detection

### Trigger Sources

A phishing incident may be detected through any of the following:

| Source | Example |
|---|---|
| User report | Employee forwards suspicious email to security team |
| Email gateway alert | Automated detection of malicious link or attachment |
| SIEM alert | Wazuh/Splunk rule fires on suspicious outbound connection |
| EDR alert | Microsoft Defender flags malicious file execution |
| Threat intelligence feed | Known phishing domain appears in email headers |

### Initial Information to Collect

When a phishing alert is received, immediately document:

- [ ] Date and time of email receipt
- [ ] Sender email address and display name
- [ ] Recipient email address(es)
- [ ] Email subject line
- [ ] Presence of links — list all URLs
- [ ] Presence of attachments — list file names and types
- [ ] Whether any user clicked a link or opened an attachment
- [ ] Source IP of the sending mail server
- [ ] SIEM alert ID(s) if triggered automatically

---

## Phase 2:Triage

### Severity Classification

| Severity | Criteria | Response Time |
|---|---|---|
| Critical | User credentials entered on phishing page OR malware executed | Immediate — escalate to L2 within 15 minutes |
| High | User clicked link, no confirmed credential entry | Escalate to L2 within 1 hour |
| Medium | Phishing email delivered, no user interaction confirmed | Investigate within 4 hours |
| Low | Phishing email blocked by gateway, no delivery | Document and monitor, no immediate action |

### Triage Decision Tree

```
Is this a confirmed phishing email?
        |
        +--NO --> Close ticket, document as false positive
        |
       YES
        |
Did any user interact with the email (click link / open attachment)?
        |
        +--NO --> Medium severity, proceed to containment (block sender/domain)
        |
       YES
        |
Did the user enter credentials on a phishing page?
        |
        +--NO --> High severity, escalate, check for malware execution
        |
       YES
        |
CRITICAL -- Escalate immediately, force password reset, check for account compromise
```

### Indicators to Investigate

**Email header analysis:**
- Does the Reply-To address differ from the From address?
- Does the SPF/DKIM/DMARC check fail?
- Is the sending domain newly registered (under 30 days)?
- Does the sender domain spoof a legitimate organisation?

**Link analysis:**
- Submit URLs to VirusTotal — any detections?
- Check domain age on WHOIS
- Does the URL redirect to a login page mimicking a legitimate service?
- Is the domain on any known phishing feed (PhishTank, URLhaus)?

**Attachment analysis:**
- Submit file hash to VirusTotal
- What file type? Macros-enabled Office documents are high risk
- Was the file executed? Check EDR telemetry for process creation events

---

## Phase 3:Containment

### Immediate Containment Actions

**If email not yet opened:**
- [ ] Request email gateway to quarantine and delete the email from all mailboxes
- [ ] Block sender domain at email gateway
- [ ] Add phishing URL(s) to web proxy blocklist

**If link was clicked:**
- [ ] Block phishing URL(s) at web proxy immediately
- [ ] Isolate affected endpoint if malware execution is confirmed
- [ ] Preserve endpoint memory and disk image before remediation
- [ ] Notify affected user,do not let them continue working on potentially compromised device

**If credentials were entered:**
- [ ] Force immediate password reset for affected account
- [ ] Disable account temporarily if reset cannot be confirmed
- [ ] Check for any logins from unusual IPs or geographies in last 24 hours
- [ ] Check for any email forwarding rules created on the compromised account
- [ ] Review any actions taken on the account in the 30 minutes post-phishing

**If malware was executed:**
- [ ] Escalate to L2 immediately,this is out of Tier 1 scope
- [ ] Isolate endpoint from network
- [ ] Preserve forensic evidence
- [ ] Document everything done so far and hand off with full notes

---

## Phase 4:Eradication

### Actions to Confirm Threat is Removed

- [ ] Confirm phishing email deleted from all mailboxes in the organisation
- [ ] Confirm phishing URL blocked at gateway and proxy
- [ ] If malware was involved then confirm with L2 that endpoint has been cleaned or reimaged
- [ ] Confirm no persistence mechanisms were established (check scheduled tasks, registry run keys, startup items)
- [ ] Confirm no lateral movement occurred by  reviewing authentication logs for unusual access patterns
- [ ] Search SIEM for any other endpoints that made connections to the same phishing domain

### Search Queries

**Wazuh:find other hosts contacting phishing domain:**
```
data.srcip:* AND data.url:"phishing-domain.com"
```

**Windows Event Log:check for new user accounts created post-compromise:**
```
EventID:4720 AND TimeCreated:[incident-time TO now]
```

**Check for new scheduled tasks:**
```
EventID:4698 (A scheduled task was created)
TimeCreated:[incident-time TO now]
```

---

## Phase 5:Recovery

- [ ] Re-enable any accounts that were disabled during containment
- [ ] Confirm password reset is complete and new credentials are working
- [ ] Remove endpoint isolation if malware was cleared
- [ ] Monitor affected account and endpoint for 48 hours post-incident for any re-infection signs
- [ ] Confirm user has been notified of the outcome and given awareness guidance
- [ ] Remove temporary IP blocks or blocks that are no longer needed

---

## Phase 6:Post-Incident Review

### Incident Documentation (complete within 24 hours of resolution)

**Incident Summary:**
- Date and time of detection
- Date and time of resolution
- Total time to contain
- Users affected
- Systems affected
- Data potentially accessed or exfiltrated

**Root Cause:**
- How did the phishing email bypass email security controls?
- What could have prevented this incident?

**Lessons Learned:**
- What detection gaps were exposed?
- What process improvements are recommended?
- Are additional SIEM rules needed?
- Is additional user awareness training needed?

### Metrics to Record

| Metric | Value |
|---|---|
| Time to detect | |
| Time to triage | |
| Time to contain | |
| Time to eradicate | |
| Total incident duration | |
| Users who clicked | |
| Credentials compromised | |
| Systems isolated | |

---

## Escalation Criteria

Escalate to L2 immediately if any of the following are confirmed:

- User entered credentials on a phishing page
- Malware was executed on an endpoint
- Evidence of lateral movement or privilege escalation
- Multiple users affected across different departments
- Executive or privileged account targeted or compromised
- Data exfiltration is suspected
- Attacker established persistence on any endpoint

---

## Communication Templates

### User Notification:Phishing Email Detected

> Subject: Security AlertPhishing Email Received
>
> Hi [Name],
>
> Our security team has identified that you received a phishing email. Please do not click any links or open any attachments in this email. If you have already interacted with it, please contact the security team immediately at [contact].
>
> We are investigating and will update you shortly.
>
> Security Team

### User Notification:Credentials Potentially Compromised

> Subject: Urgent Password Reset Required
>
> Hi [Name],
>
> As part of our response to a recent security incident, we need you to reset your password immediately. Please follow this link [link] and complete the reset within the next 30 minutes.
>
> If you have any questions, please call us directly at [contact].
>
> Security Team

---

## References

- NIST SP 800-61 Rev 2:Computer Security Incident Handling Guide
- MITRE ATT&CK T1566:Phishing
- MITRE ATT&CK T1078:Valid Accounts (post-credential theft)
- Microsoft Incident Response Playbooks
- CISA Phishing Guidance
