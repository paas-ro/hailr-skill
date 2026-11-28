# Hailr reference

Ids come from the tools that list them: a campaignId from list_campaigns, a threadId from list_leads, an approval id from the answer of the tool that asked.

## Read

| Tool | What it gives | What it needs |
|---|---|---|
| get_account | The plan, the delivered messages left, what the plan includes each month, the setup checklist and whether the email address is verified. | Nothing. |
| list_campaigns | Every campaign, newest first: name, status, pause reason, websites found, scouted and contacted. | Optionally a status. |
| get_campaign | One campaign: goal, sender, message, strategy, website counts per status, why the search stopped or waits, the message test numbers. | campaignId. |
| list_campaign_websites | One page of a campaign's websites, best first (at most 50). | campaignId; optionally page, limit, status (pending, queued, sent, replied, failed, skipped), tier, part of a domain. |
| list_leads | The lead conversations, newest first. | Optionally status (open, new, replied, closed, all), campaignId, limit. |
| get_lead | One conversation: every message, our outreach message and the stored draft reply. | threadId. |

## Change, without approval

Nothing here searches, sends or deletes anything.

| Tool | What it does | What it needs |
|---|---|---|
| create_campaign | Makes a draft campaign. | The wizard's fields: name, goal type, goal (who, where, what you offer), language, contact method, sender name and company, the sender's phone for a campaign that fills contact forms, message mode and text. |
| generate_strategy | Makes the buyer profiles and their searches for a draft (up to two minutes). | campaignId of a draft. |
| write_message | Writes a message with the app's assistant and returns it without saving it. | campaignId; optionally kind (ready, brief, improve-brief, subject), a text to start from, what to change. |
| update_campaign | Saves changes. A draft: any field and the strategy. A launched campaign: only what its page edits; the speed and the search limit are saved at once, the message, subject, sender name and phone and the message test ask for approval (below). | campaignId and the fields to change. |
| pause_campaign | Pauses a campaign after the batch in hand. | campaignId. |
| finish_campaign | Finishes a paused or waiting campaign, so it no longer counts as active. | campaignId. |
| pause_search | Pauses the search for new websites; scouting and contacting go on. Resume search on hailr.ai continues it. | campaignId. |
| stop_search | Ends the search for new websites for good; scouting and contacting go on and the campaign completes once they are done. | campaignId. |
| duplicate_campaign | Copies a campaign as a new draft. | campaignId. |
| new_angle | A new draft from a campaign with a fresh strategy that avoids the buyer profiles already tried. | campaignId. |
| draft_lead_reply | Writes the draft reply of a conversation again and stores it. | threadId. |
| set_lead_status | Closes a conversation or opens it again. | threadId and status (new, replied, closed). |

## Ask for the person's approval on hailr.ai

Each answers with a summary and a link; nothing happens until the person clicks Approve there. The link works once, for 15 minutes.

| Tool | What the approval does | What it needs |
|---|---|---|
| launch_campaign | Launches a draft: the search starts and the companies that fit are contacted. | campaignId of a draft whose strategy was made from its current goal. |
| resume_campaign | Resumes a paused campaign as its page's Resume does. | campaignId of a paused campaign. |
| send_lead_reply | Sends the reply from the conversation's reply inbox. | threadId and the reply exactly as it will be sent. |
| delete_campaign | Deletes a campaign with its websites. It cannot be undone. | campaignId. |
| update_campaign (a campaign that is not a draft) | Changes the message, subject, sender name or phone or the message test; the page shows every changed field with its whole new text. The companies not contacted yet get the new version from the next batch. | campaignId and the new values. |
| get_approval | The outcome: pending, approved (running now), unknown (approved over 10 minutes ago with no result: the person checks the campaign in Hailr), cancelled, done, failed or expired. Say the action ran only when it says done. | The approval id. |

## Refusals and what to tell the person

Give the sentence the tool answers. In plain words:

- The plan does not include it (an email campaign, personalized messages, the lead inbox, the message test, Regenerate draft, a speed, one more active campaign): the person can upgrade at https://hailr.ai/billing.
- Fewer than 10 delivered messages left: a campaign needs 10 to start or resume. The person can top up or upgrade at https://hailr.ai/billing.
- The free trial search is used: the first payment lifts it, at https://hailr.ai/billing.
- The email address is not verified: the person verifies it from the link Hailr emailed; the dashboard shows how.
- A key is missing (BYOK accounts): the person adds it in Settings on hailr.ai.
- Today's limit for an AI step is reached: try again tomorrow.
- Too many requests from this assistant: wait a minute.
- The message test needs a reply inbox: the person connects one in Settings on hailr.ai.
- Not turned on for this account: the person writes to us at https://hailr.ai/contact.
- Campaign or conversation not found: list them again; an id of another account is never found.

## Plans in plain words

- Pay as you go, Starter and Growth count delivered messages (bought, or included each month) and run on Hailr's own AI, search and proxy accounts. A personalized message counts as 2. Failed and skipped attempts cost nothing.
- Email campaigns, personalized messages, the lead inbox, the message test and Regenerate draft come with Growth and BYOK.
- BYOK runs on the account's own keys with no limit on messages.
- Until the first payment, an account runs one campaign at a time and one search of up to 1,500 Google searches.
- get_account says what the account's plan includes; https://hailr.ai/billing shows the plans.
