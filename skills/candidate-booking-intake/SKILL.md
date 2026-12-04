# Candidate booking intake

## Verify the person before sending

- Match the person against stored records before you send any confirmation email, invite, reminder email or resume request.

- Search the people files, workspace cards and Notion tables by name, phone, email and thread.

- Treat a screenshot alone as unidentified until a stored record matches a name, handle, phone or email in it.

- When the match is confident, send the confirmation and set the reminders at once.

- When no stored record matches, or two could fit, ask Tom one verification question with the candidates you found and send nothing until he answers.

- When Tom corrects the person after a send, stop at once, delete the calendar event and pending reminders, send no cancellation notice unless he orders one, and ask who the call is with.

## Treat a booked candidate as known

- Act at once when a matched candidate books through Calendly or another link.

- Use the standard pattern without asking whether Tom knows them.

- **约了电话的人不发跟进邮件（Tom 2026-12-04 再定）**：一约上通话，跟进 #2/#3 全部取消——卡改 replied、Notion 改 Screening 并清 Follow-up Due；扫轮只读 stage=contacted 的卡，replied 的自动排除，不用再逐个点名跳过。

- Set 30-minute and 10-minute popup reminders directly on the Google Calendar event (patch its reminders.overrides, useDefault false; verify by reading the event back). Never create duplicate Mac/iPhone calendar events or Apple Reminders for the call, and never set iPhone reminder retries — Tom 2026-12-04: Google Calendar is the only reminder channel for him.

- Send candidate reminder emails 1 hour and 30 minutes before the booked time.

- Send the resume request email when no resume is on file yet.

- Report the booking in one line with the name, time, Meet link and what you set, and name any open question.

- When the booking carries no role information, still set every reminder and say the role is unknown.

- Open a later call by confirming the role they have in mind when no role email reached them.

## Verify the booked time

- Never take the time from a Calendly email as the booked time, since the mail can show a different timezone from Beijing time.

- Read the matching calendar event before you set any reminder or report the time, and use its start and end as the booked time.

- When the Calendly mail time and the calendar event time disagree, trust the calendar event and report its Beijing time.

- Set the popups and reminder emails from the verified calendar time, not from the mail time.

- If no matching calendar event exists yet, say the time is unverified and set no reminders from the mail time.

## Match an inbound contact first

- Search stored records before you call any inbound texter, caller or emailer unidentified.

- Match the phone number, email and thread against the people files, workspace cards and Notion tables.

- Match the message content and timing against earlier rounds for the same person, including a June round or an earlier role.

- Treat a match on number plus thread as the same person even when the name differs in form.

- Record a newly confirmed number or address in the person file and the contact record at once.

- Never send a draft that asks an already recorded contact for their full name.

- When no stored record matches, say so plainly and list exactly what you searched.

## Available connectors

- [Calendly](/opt/hatch/connectors/calendly/CONNECTOR.md) for the booking link and invitee details.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for the booked event and the Meet link.

- [Gmail](~/workspace/custom-connectors/custom.gmail/CONNECTOR.md) for the reminder emails and the resume request.

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- When the identity match is close but not certain, ask Tom one verification question before writing the contact into any record or sending anything.

- When a booked candidate no-shows, send the no-show follow-up only on his order and record it in the same line as the send.