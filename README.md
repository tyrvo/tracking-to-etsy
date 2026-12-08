# Tracking numbers to Etsy orders

A recipe for a small script that takes tracking numbers and marks the matching Etsy orders as shipped, so you stop copy-pasting them by hand.

This is not an app. There is no code in this repository. It is the idea, the logic, a list of safety rules, and a prompt you paste into Claude so it builds your own version for your own setup.

## The problem

Your orders ship from somewhere else: a print-on-demand supplier, a fulfilment partner, a label tool, your own packing bench. Each parcel gets a tracking number. Etsy needs that number on the order.

So every day you open one screen, copy a number, open another screen, find the right order, paste it, save. Repeat for every order. It is dull, and one slip puts the wrong number on the wrong customer.

## How the tool works

1. **Collect tracking numbers.** Get them from wherever they already exist in structured form: a supplier export (CSV), a supplier API, a label tool's export, or parsed e-mails. Each row needs a tracking number, a carrier, and something that identifies the order.
2. **Find the open Etsy orders.** Ask Etsy for orders that are paid and not yet shipped.
3. **Match.** Pair each tracking row with one Etsy order, using an identifier both sides share (an order number you put in a note or reference, for example). Do not match on names or addresses alone.
4. **Check before writing.** One tracking row, one order, order still unshipped, tracking number not empty, carrier known. Anything else goes to the exceptions list.
5. **Write to Etsy.** Submit the tracking number and carrier for that order through Etsy's official API.
6. **Log.** Write one line per action: time, order, tracking number, result. Keep the log.
7. **Report exceptions.** Rows with no matching order, orders with no tracking, duplicates, API errors. A person looks at these. The script never guesses.
8. **Run on a schedule** once the dry runs look right.

## Rules it must never break

- Never mark an order shipped without a real tracking number.
- Never write to the same order twice. Record what you already sent and check it first.
- Dry run first. The default mode only prints what it would do. Writing is a separate switch you turn on yourself.
- Stop on anything unexpected. An unknown response or a surprising file format means stop and log, not push on.
- Match on a shared identifier, never on a guess.
- Keep a log of every attempt, successful or not.
- A human reviews the exceptions.
- Keep secrets in a local file that is never shared, never committed, and never pasted into a chat.

## What you need

- An Etsy seller account with an active shop in good standing.
- Access to Etsy's official Open API (v3). Etsy's help article says sellers who need only their own shop's data should register a "seller app" in Etsy's developer portal, and that eligible sellers are usually approved within minutes. Registration gives you an API key (a "keystring") and a shared secret. Keep the secret private. Check the portal for the current steps, because Etsy changes them.
- Permission (OAuth scope) `transactions_w` to write tracking, and `transactions_r` to read orders. You grant them once through Etsy's OAuth login for your own shop. Access tokens last about an hour, and the script uses a refresh token to get new ones.
- The endpoint Etsy documents for this is `createReceiptShipment`: `POST /v3/application/shops/{shop_id}/receipts/{receipt_id}/tracking`. Etsy says that each successful call sends a notification email to the buyer, and that tracking code and carrier are required for orders shipped within the United States over $10, and for orders shipped to India.
- Tracking numbers in a structured form (see step 1).
- A computer that can run a small script on a schedule, and Claude.

Use the official API. Do not drive the Etsy website with a browser bot. Etsy's terms may restrict automated access to its site outside the API, so read the current API Terms of Use and Terms of Use yourself before you build anything.

## The prompt

Paste this into Claude. Claude will ask you questions first. Answer them honestly, including "I don't know".

````text
You are helping me build a small personal tool for my own Etsy shop. The tool takes tracking numbers from wherever mine come from and adds them to the matching Etsy orders through Etsy's official Open API (v3), so I stop copy-pasting by hand.

Work in this order and do not skip ahead.

STEP 1 - Questions first. Before you design anything, ask me these, a few at a time, in plain language:
- Where do my tracking numbers come from today (supplier website export, supplier API, label tool, e-mail, spreadsheet, something else)? Can I show you a sample with fake or blanked-out data?
- How do I identify an order on both sides (an order number, a reference field, something else)?
- Roughly how many orders per day, and which countries do I ship to?
- Which computer will run it, and can it stay on or be scheduled?
- How comfortable am I with a terminal and with code, from 1 to 5?
Then summarise my answers in a few lines and ask me to confirm.

STEP 2 - Plan. Propose a short plan in plain English: the files you will create, how a tracking number travels from the source to Etsy, and what the tool does when something does not match. Ask me to approve it. Use the simplest language and tools that fit my comfort level, and explain any term you use.

STEP 3 - Etsy access. Walk me through getting API access one small step at a time. Tell me to check Etsy's current developer documentation, because the steps change. Cover: registering an app for my own shop, getting the API key, the OAuth login for my own shop, and the scopes transactions_r and transactions_w. Tell me what to do if Etsy returns an access error (403) on the tracking endpoint. Secrets: store the API key, shared secret and tokens only in a local .env file on my computer. Add that file to .gitignore. Never ask me to paste a secret or token into this chat, and never print one in logs or error messages. If I do paste one by mistake, tell me to replace it.

STEP 4 - Build, in small pieces. Build and explain one piece at a time, and wait for me between pieces: (a) read tracking data from my source, (b) fetch my open orders from Etsy, (c) match them, (d) write tracking to Etsy. Build these rules in from the start:
- Dry-run is the default. Writing to Etsy only happens when I pass an explicit flag.
- Never mark an order shipped without a non-empty tracking number and a known carrier.
- Never write to the same order twice. Keep a local record of what was already sent and check it first.
- Match only on the shared identifier I gave you. If a match is not exact, do not write: put it on an exceptions list.
- Stop on anything unexpected (unknown file format, unexpected API response, rate-limit or server errors). Log it and exit instead of guessing or retrying forever. Use a small, limited number of retries with waiting, and respect Etsy's rate-limit responses.
- Keep a plain-text log with one line per attempt: time, order, tracking number, result.
- After each run, print a short summary: written, skipped, exceptions.
- Ask me to review the exceptions list. Never resolve exceptions on your own.

STEP 5 - Tests before real orders. Write tests that use fake data only: a normal match, a missing tracking number, a duplicate row, an order already shipped, an unknown carrier, a malformed file, an API error. Run them and show me the results. Then do a dry run against my real open orders (read-only) and show me exactly what it would write. Do not enable writing until I have read that output and told you to.

STEP 6 - First real write. Start with one single order that I choose. Show me how to check it on Etsy. Only then widen to all orders.

STEP 7 - Scheduling and checks. Help me schedule it on my computer in a way I understand, and give me a short checklist to confirm it worked: the order shows as shipped on Etsy with the right tracking number, the log line exists, the buyer got the notification, the exceptions list is empty or reviewed, and a second run does not write anything twice.

Throughout: explain what you are doing in plain language, do not add features I did not ask for, tell me when you are not sure about an Etsy detail instead of guessing, and remind me that I am responsible for my own shop.
````

## Limits and honesty

- This will not fix bad data. If the supplier gives no order identifier, matching needs another plan.
- Etsy's tracking endpoint sends the buyer an email each time a tracking number is successfully submitted. That is why "never write twice" is a rule.
- Etsy's documentation says this endpoint is restricted in some regions, where it is only available to approved fulfilment partners and certain app types, including personal-use apps owned by the authenticated seller. If you get a 403 even though your key and scope are valid, Etsy tells you to contact Etsy API support.
- Etsy limits how many calls you can make per second and per day. The numbers are shown in your developer portal, not published in the docs.
- Supplier formats and APIs change. The script will break one day. That is why it stops and logs.
- Etsy's API and rules change too. Check the official docs before relying on any detail here.
- I am not affiliated with Etsy. You are responsible for your own shop, your data and your customers.

## Questions

DM @tyrvo.tools on Instagram.

Licence: CC BY 4.0 (see LICENSE).
