# DialHaven: running the AI phone-receptionist call workflows

**Travis Gadow, Automation & Operations Specialist**

DialHaven is a small company in the San Francisco Bay Area that provides AI phone receptionists for small businesses. I have worked there since January 2026, full-time since November 2026. This write-up covers the call workflows I look after. It does not claim production-scale traffic or an uptime guarantee.

I'm not a programmer: my side is the n8n workflows and the day-to-day running of the service.

## My role

I look after the n8n workflows, run test calls and sort out problems when something goes wrong.

## How a call flows

```mermaid
flowchart LR
  A[Caller] --> B[Twilio phone number]
  B --> C[AI receptionist]
  C --> D[Calendar booking]
  C --> E[n8n post-call workflow]
  E --> F[Call summary]
  E --> G[Lead log and alerts]
```

After each call, an n8n workflow writes a summary, logs the lead and alerts the right person. The service runs on an Ubuntu server.

## Problem: every call logged twice

**Symptom:** one call created two summaries, two log rows and two alerts.

**What I found:** the workflow logs showed the same call arriving twice, from two different triggers.

**Fix:** before writing anything, the workflow now checks whether the call is already logged and stops if it is. If that check itself fails, the call is still processed: a duplicate alert is better than losing a lead.

**Check:** a controlled test call in September 2026 was booked and recorded once, with no errors. This was a test, not a measurement under real call volume.

## Problem: lead records missing without a warning

A step that writes leads to the log was missing its column setup. It failed, but the workflow was set to carry on, so nobody noticed the missing records.

I fixed the column setup and checked how failed writes are retried and followed up. The September review also found other workflow faults and gaps in monitoring.

## Keeping it running

- Daily backups stored off the server, with daily and monthly copies kept.
- Each backup is checked automatically to make sure it is complete and readable.
- A restore test confirmed the workflow data could be recovered. A full rebuild on a clean server has not been tested yet.
- Health checks with alerts for the services and the phone line.
- Passwords and keys are kept out of shared workflow files.
- The previous setup was kept as a fallback during the September changeover.

## What I can talk about in an interview

- How a call moves from the phone number to the summary and the lead log.
- How the logs showed the duplicate calls and the missing lead records.
- Why it is better to risk a duplicate alert than to lose a lead.
- Backups: what a successful backup check proves, and what still needs a full restore test.

## Scope

This is a summary of the September 2026 setup. It contains no customer records, account details, passwords or server addresses. The diagram was drawn for this write-up.
