# DialHaven: running the AI phone-receptionist call workflows

**Travis Gadow, Automation & Operations Specialist**

DialHaven is a small company in the San Francisco Bay Area that provides AI phone receptionists for small businesses. I have worked there since January 2026, full-time since November 2026. This write-up covers the call workflows I look after.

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

After each call, an n8n workflow writes a summary, logs the lead and alerts the right person. When a caller asks for an appointment, it goes straight into Google Calendar and the business gets a summary by email.

## Problem: every call logged twice

**Symptom:** one call created two summaries, two log rows and two alerts.

**What I found:** the workflow logs showed the same call arriving twice.

**Fix:** the workflow now checks whether the call is already logged before writing anything. If that check fails, the call is still processed: a duplicate alert is better than losing a lead.

**Check:** a test call in September 2026 was booked and recorded once.

## Problem: lead records missing without a warning

A step that writes leads to the log had stopped working, and nobody was told, so some leads were not recorded. I fixed the step and checked that failed writes are now followed up.

## Keeping it running

- Daily backups, with daily and monthly copies kept.
- Automatic alerts when something stops working.

## What I can talk about in an interview

- How a call moves from the phone number to the summary and the lead log.
- How the logs showed the duplicate calls and the missing lead records.
- Why it is better to risk a duplicate alert than to lose a lead.

## Scope

This is a summary of the September 2026 setup. It contains no customer records, account details, passwords or server addresses. The diagram was drawn for this write-up.
