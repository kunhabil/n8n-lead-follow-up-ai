# Lead Follow-Up and Nurture (n8n + Gemini)

**Every new lead gets a personal email straight away, then up to four more over two weeks. The emails stop once the lead replies or books a call.**

Built by **Tatkun Habila** with n8n and Google Gemini. 18 nodes, plus a 2-node error handler.

![Full workflow](screenshots/full-diagram.jpg)

## The problem

Following up by hand is one of the first things to slip when a business gets busy. Leads who showed real interest go quiet because nobody wrote to them again.

## What the workflow does

**New leads**
1. **New Lead**: a form takes the lead's name, email, type (Attended, No-show or Enquiry) and notes.
2. **Save Lead**: adds them to Google Sheets as Active.

**Daily follow-ups**

3. **Daily Check**, **Get Active Leads** and **Due Today**: every day at 09:00 (Africa/Lagos), finds the leads whose next email is due.

**Writing and sending**

4. **Prepare Touch**: works out which email this is (1 to 5), its subject line and when the next one is due.
5. **Write Email (Gemini)**: writes a short plain-text email using the lead's name, type and notes. It is told never to invent facts, results, prices or testimonials.
6. **Update Lead**: records the email in the sheet before it goes out, so a sheet error can't make the same email go out twice.
7. **Send Email**: sends it from Gmail, with a line telling the lead how to opt out.

| Email | When | Purpose |
|---|---|---|
| 1 | Straight away | Welcome them and invite them to book |
| 2 | Day 2 | One useful tip related to their notes |
| 3 | Day 5 | Ask about their main challenge |
| 4 | Day 9 | Address a common hesitation |
| 5 | Day 14 | Polite final check-in |

**Stopping when they respond**

8. **Reply Received** and **Call Booked**: check Gmail and Google Calendar every minute.
9. **Get Response**, **Find Lead** and **Is New Response**: match the reply or booking to a lead by email address.
10. **Stop Sequence**: marks the lead as Replied or Booked, so no more emails go out.
11. **Notify Sales**: emails the sales team the lead's details and their response.

**Error handling**: the Google Sheets and Gemini steps retry on failure. If an email can't be written or sent, the lead is tried again at the next 9 AM check, and a separate **Error Alerts** workflow emails the admin who was missed and why.

## Screenshots

| Section | Screenshot |
|---|---|
| Sending the emails | ![](screenshots/01-send-emails.jpg) |
| Stopping on a reply or booking | ![](screenshots/02-stop-on-response.jpg) |

## Tech stack

n8n · Google Gemini · Gmail · Google Sheets · Google Calendar

## Files

- `workflows/lead-follow-up-and-nurture.json`: the main workflow
- `workflows/error-alerts.json`: the error handler

## Setup

1. Import both JSON files into n8n (**Workflows → Import from File**).
2. Connect credentials: Google Sheets OAuth2, Gmail OAuth2, Google Calendar OAuth2 and a Google Gemini API key.
3. Create a Google Sheet with a tab called **Leads**, format the columns as plain text, and add these headers:
   `email | name | lead_type | notes | status | touch_count | next_touch_date | last_contacted | last_response`
4. Replace the placeholders:
   - `YOUR_GOOGLE_SHEET_ID` in the 6 Google Sheets nodes
   - `[Sender name]`, `[Business name]`, `[What we offer]`, `[Replay link]` and `[Booking link]` in **Write Email**
   - `sales@example.com` in **Notify Sales** and `admin@example.com` in **Error Alerts**
5. Choose your bookings calendar in **Call Booked**.
6. Publish **Error Alerts** and set it as the main workflow's **Error Workflow**.
7. Add yourself as a test lead, check the email and the sheet, then publish.

No API keys or secrets are included in this repository.

## Good to know

- This version was tested with sample data. Run your own test before using it with real leads.
- Submitting the form again with the same email address restarts that lead's emails.
- An out-of-office reply counts as a reply and stops the emails.

## Adapting it

Works for anyone who collects leads and struggles to keep up with them: webinar hosts, coaches, consultants, training companies and service businesses. Common extensions: WhatsApp or SMS alongside email, a CRM instead of Google Sheets, or your own website form instead of the n8n form.

## Want this for your business?

I build AI automation systems for service businesses. Reach out on [LinkedIn](https://www.linkedin.com/in/tatkunhabila) or X [@_CooKun](https://x.com/_CooKun).

More work: [Speed to Lead AI workflow](https://github.com/kunhabil/n8n-speed-to-lead-ai) · [Invoice Processing Automation](https://github.com/kunhabil/n8n-invoice-processing-ai)
