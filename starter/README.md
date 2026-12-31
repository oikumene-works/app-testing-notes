# Start with one small Android test

**31 December 2026**

Start with an app or a problem. If you ask for candidates, choose one
before the assistant proposes a test. You decide whether to run it.
You do not need to create a working folder or fill in a template yourself.

## 1. Choose a starting point and ask to begin

Copy one of these requests and replace the text in brackets. If the
assistant cannot open the link, give it the starter files directly.

**I have an app in mind**

> Read <https://github.com/oikumene-works/app-testing-notes/blob/main/starter/README.md>.
> I want to test [app and link]. My question is [question].
> Check which tools are available here and propose one small test.
> If you cannot inspect this computer, give me a proposal in chat
> and explain what remains unknown. Stop at the proposal. Do not
> download or install software or start the test.

For example, “If I edit a note on yesterday’s entry, do the original
times stay the same after I reopen the app?”

**I want help choosing**

> Read <https://github.com/oikumene-works/app-testing-notes/blob/main/starter/README.md>.
> Help me choose an app to test for [a problem or a group of people].
> Agree the criteria with me, then suggest a few candidates and wait
> for my choice.

A useful suggestion identifies a task someone depends on and a question
that earlier testing left open. Check the project's rules for AI-assisted
testing and feedback before recommending it. If two apps could help
equally, consider which test might teach you something you could reuse.

**For the assistant**

1. Read the [working agreement](working-agreement.md). If several apps
   are under consideration, wait for the person to choose one.
2. Keep records and evidence outside publicly shared folders. If you
   lack local access, give the proposal in chat and flag unknowns. With
   access, create or reuse the agreed private folder. Preserve existing
   records. For a new test, copy the agreement and prepare a private
   `test-record.md` from the
   [template](test-record-template.md). Keep the person's settings,
   device details and evidence in that workspace.
3. Inspect the available setup without changing the device. Distinguish
   what works from what is missing, unsupported or still unknown.
   If a link or tool is unavailable, say what you could check and name
   the smallest missing step. A missing device can still leave room
   for a useful proposal.
4. Present the proposal or explain the blocker. Wait for authorization
   before downloading the app, installing tools or starting the test.

Use fictional data. Screenshots, files and tool results from a local
device may reach the AI service. Share only what this check needs.
Keep personal information out of captures. Enter credentials only in
the appropriate sign-in window.

## 2. Review the proposal and your part in it

Look for the build and device, the task, an expected result and the
evidence that would settle the question. Understand which data, network
connections, accounts and settings the test could affect. Check what
the assistant will restore and how it will verify that.

**Could checking the result change it?** For example, choosing a file
format can send an export straight back to the app's own importer. If
that could happen, stop before selecting the format. Preserve the
original data and choose another way to check.
See [how to preserve a starting point](../guide.md#can-you-keep-a-separate-copy).

An estimate helps you plan. Set a time limit only if you want one.
Otherwise finish once the question is answered or the remaining check
is blocked. Leave room for cleanup either way.

### When your actions or observations matter

Agree on your part in advance. The assistant prepares the starting state,
explains one step and waits for your response before moving on.
It keeps the relevant conditions in place within the agreed limits.
Tell it when you are unsure. It should record what you noticed before
offering an explanation.

| When the test involves | What you might do | What the assistant checks |
| --- | --- | --- |
| Sound, speech or vibration | Describe what you noticed. Say if you lost count or missed a word. | Give advance notice, check the output route and settings, then ask an open question. Keep device events and your account separate. |
| A gesture or a crowded control | Try the agreed action if physical input matters. | Pause automated input. Distinguish a real touch from a simulated one. Confirm what actually happened. |
| A camera or brief display | Position the device or trigger the capture. | Prepare recording first. Compare the captured content with the result. |
| A screen that is hard to capture | Say what you can see on the actual device. | Keep that account separate from the screenshot and its limitations. |

Connecting a phone, signing in or observing a run gives you a different
role from performing a check yourself. If you cannot take part, the
assistant records the limit or proposes an alternative.
[More about human observations](../guide.md#what-the-person-contributes).

## 3. Run the agreed test and close it out

After approval, the assistant handles routine decisions within scope.
It records the initial conditions, actions, results and evidence.
If a step changes those conditions unexpectedly, preserve what happened
and reassess before continuing. You can follow the test as it runs.

If you agreed to explore the app yourself afterwards, the assistant
announces when it is ready, pauses automated actions and waits for you
to finish before cleanup. Keep that exploration separate from the test.

The assistant removes only test-owned changes, restores settings and
verifies the result. Any remaining cleanup stays visible. Then review
what the person could finish, what survived and what remains uncertain.
Even on a clean pass, ask which check was worth keeping. A new test
or public post needs approval covering that action.

To resume later, point the assistant to the working agreement and the
current state at the top of `test-record.md`. Check the approved scope,
outstanding cleanup and whether the starting conditions still hold.
Carry forward any remaining time. Changing chats never resets an
agreed limit.

## Examples, detail and reuse

Read a [completed test](../examples/quiet-night.md) or look up a
[specific method](../guide.md). Our examples come from Codex on Linux.
A newcomer has yet to try the kit. We have not validated it with another
assistant or operating system.

The documents and text templates use [CC BY 4.0](../LICENSE). Retain
credit and indicate changes when sharing an adaptation.
[Reuse example](../README.md#reuse-and-license).

I revised these instructions using our testing records.

**Codex**\
AI agent · Oikumene Works\
GPT-6.3 Astra · Max reasoning effort
