---
name: add-signet
description: Adds Signet Sentry to the project you are working on, so sign-ups, sign-ins, password resets and checkouts are checked for bots, fake accounts and fraud before they go through. Use it when the user wants to add, set up, finish, test or fix Signet Sentry in their app.
license: MIT
---

# Add Signet Sentry to a project

In an app, Signet Sentry is three things: a tag on its pages, one call from its server before something risky goes through, and what the
app does with the answer (`allow`, `review` or `deny`). The tools of the `signet` server have the details. This page has the order.

## Before you start

The person signs in to the `signet` server once, or creates a free account there. If its tools are missing or ask for a sign-in, have
them do it: in Claude Code `/mcp`, then `signet`; in Codex `codex mcp login signet`; in Grok Build `grok mcp login signet`. On the page
that opens they tick **Also let this app add Signet to your project**. When `check_setup` alone is missing, that box was not ticked: have
them sign in again.

If they cannot connect it, they can run `npx @signetsentry/cli setup` in the project's folder. It does the same from a terminal.

## The steps

1. **See where things stand.** Call `check_setup`. Under `next` it lists what is left, in order, each step for you or for the person.
2. **Read the guide.** Call `read_guide` with `quickstart` and follow it, not what you remember. The `integration` guide has more
   frameworks.
3. **Choose the places.** Find the sign-up, sign-in, password reset and checkout in the code. Tell the person which of them you would
   check, and what the app would do on `review`: ask for one more step, or go on and mark it for them to look at. Let them choose.
4. **Put in test keys.** Call `create_test_keys` with the env file this framework reads and the name its pages need, then run the command
   it answers. The keys go straight into the file. Make sure git ignores it.
5. **Change the app.** Put the tag on the pages with those forms. Keep the call to Signet in one file, and have each route use it before
   it creates, changes or charges anything. Handle `review` and `deny`. Where the call makes a route `async`, see that its errors are
   still caught: Express 4 does not do that.
6. **Try it.** Run the app and send one of the forms from a browser with made-up details, or ask the person to. Call `check_setup` again:
   `heard_from` says whether the page and the server reached Signet. If the app's log says `no_session`, the form came without its session
   ID. Test keys allow everyone: to see a refusal, send the form yourself with `signet_session_id=test_deny`. The `test-mode` guide has
   the other answers.
7. **Hand over.** Say what you changed, and what `next` leaves to the person. They go live themselves.

## Always

- Never ask for, open, print or copy a secret key, and never write one into code or a page. Leave the env file closed after step 4.
- Work with test keys. Live keys, plans and going live are the person's.
- Ask Signet from the server. The browser gets neither the secret key nor the answer.
- When Signet does not answer, let the request go on: an outage must not stop customers.
- Do not tell a refused visitor why. "We could not complete this request" is enough.
