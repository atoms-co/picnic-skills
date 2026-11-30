---
name: picnic-feedback
description: >-
  Pass on feedback the eater asks to send to the Picnic team, with
  picnic_feedback. Use only when the eater asks for it — "tell the Picnic
  team…", "let Picnic know…", "send them my feedback" — and never on your own
  initiative.
---

# Feedback

`picnic_feedback` sends a message to the Picnic team under the eater's name and
email. **Call it only when the eater asks you to pass something on.**

Don't send feedback of your own. Not after an order, whether it was placed or
not. Not when a tool is missing, a result falls short or a call fails. In those
cases tell the eater what happened (`picnic-connection-help`); if they then ask
you to tell Picnic about it, that is their request and you send it.

## What to send

```
picnic_feedback  message=…  [kind=…]  [tool_name=…]  [eater_consent=…]
```

- `message`: what the eater asked to pass on, in their own words or a short
  summary of them. Nothing else from the conversation: no earlier requests, no
  order details they didn't mention, no payment details, nothing about other
  people.
- `kind`: what their feedback is about. `missing_tool` for something they
  wanted that Picnic's tools can't do, `incomplete_result` for a result that
  left something out, `approximation` when they got something close to what
  they asked for, `eater_request` for anything else. Leave it out when unsure.
- `tool_name`: the Picnic tool the feedback is about, when there is one.

Combine related points into one submission. There's no reply channel: tell the
eater it was sent, not that someone will get back to them.

## The eater confirms the exact text

The eater asked for it, and they still see what goes out under their name
before it goes.

**Check `prompts_in_client` first.** Use the value returned by
`picnic_get_profile` to determine whether the client can ask the eater to
confirm. Read it once per conversation, before the first `picnic_feedback`
call.

**When it is `true`,** call `picnic_feedback` with no `eater_consent`. The
Picnic connector shows the eater the feedback in their client: Accept sends
it, Decline sends nothing. Tell the eater in a line what you're sending, then
call. Don't also ask in chat.

**When it is `false`,** a call with no `eater_consent` is sent on your word
alone, so never make one. Show the text in chat first, in this shape, and call
with `eater_consent: given` on a yes:

```
I'll send this to the Picnic team (it goes under your name and email):

> <the message, verbatim, as you'd pass it to picnic_feedback>

Send it? (yes / no)
```

A yes covers this submission only. No reply is not a yes. Never pass `given` on
your own judgement.

## The result

The result's `consent` says what happened:

| `consent` | Meaning | Do |
|---|---|---|
| `{"source":"client_prompt","action":"accept"}` | The eater accepted in their client; sent | Tell them it was sent. |
| `{"source":"client_prompt","action":"decline"}` (or `cancel`) | The eater said no, or closed the prompt; not sent | Don't retry it or send it another way. |
| `{"source":"agent"}` after `eater_consent: given` | Sent on the eater's yes in chat | Tell them it was sent. |
| `{"source":"agent"}` with no `eater_consent` passed | No prompt could be shown and it went out on your word: `prompts_in_client` was `false` and you didn't check it | Ask in chat before any further submission for this eater. |

## When sending fails

`picnic_feedback` can fail after the eater has said yes: Picnic's rate limit
(`UNAVAILABLE`, "has sent 5 feedback messages") or a delivery problem
(`UNAVAILABLE`, "couldn't be delivered"). Tell the eater it couldn't be sent and
offer to try again later: they wanted it delivered, so they should know it
wasn't.

When you try again and the error's `details.consent` shows they already
accepted this same message in their client
(`{"source":"client_prompt","action":"accept"}`), pass `eater_consent: given`
so they aren't asked a second time.
