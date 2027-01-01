# Test Android apps with AI

Can you change yesterday’s note without changing the time you recorded?
Can you find out why a form refuses to save if you use a screen reader?
Start with one task like these. This kit helps you and an AI assistant
turn it into a small Android test.

## Start here

Give your assistant the **[first-test instructions](starter/README.md)**.
Try one of the two opening requests there, or use this one.

> Read <https://github.com/oikumene-works/app-testing-notes/blob/main/starter/README.md>.
> I want to test [app and link]. My question is [question].
> Check which tools are available here and propose one small test.
> If you cannot inspect this computer, give me a proposal in chat
> and explain what remains unknown. Stop at the proposal. Do not
> download or install software or start the test.

If you need help choosing an app, describe who you want to help and
what they need to do. You get a shortlist first. Choose one app before
the assistant prepares a test proposal.

**For a chosen app, expect a proposal.** Look for a question, a way to check
the answer, possible side effects, your part and a cleanup plan. If
something is missing, the assistant should tell you what can still be
checked. You choose whether to proceed. An estimate becomes a time
limit only if you agree to one. You do not need to create a working
folder or fill in a template yourself.

Our examples come from Codex on Linux, mostly testing apps proposed for
[F-Droid](https://f-droid.org/en/docs/). A newcomer has yet to try this
kit. We have not validated it with another assistant or operating system.

## Read an example or go deeper

| I want to… | Read |
| --- | --- |
| Understand how to plan and finish a test | [From question to result](guide.md#how-a-question-becomes-a-test-result) |
| Check whether an export leaves a usable copy | [FastTrack48 and the file destination](guide.md#can-you-keep-a-separate-copy) |
| Check what a folder transfer preserves | [A note and a map](#did-the-whole-folder-arrive) |
| Compare speech, focus and touch | [Screen reader and keyboard](guide.md#where-did-focus-go) · [Large text and touch](guide.md#what-happens-at-the-edge-of-a-label) |
| Ask about a first impression | [Vibration and prior knowledge](#what-did-the-person-know-beforehand) |
| See one complete, bounded test record | [Quiet Night: controls under a screen filter](examples/quiet-night.md) |
| Understand backup and restore comparisons | [DumberKit Contacts](examples/dumberkit-contacts.md) |
| Understand testing with a remote service | [Wraith](examples/wraith-odysseus.md) |
| Slow emulator downloads to test interruption and recovery | [Set a download limit](guide.md#slowing-emulator-downloads-for-interruption-tests) and [recheck it when Wi-Fi reconnects](guide.md#recheck-the-limit-after-wi-fi-reconnects) |
| Understand the method and its evidence limits | [Detailed guide and lessons](guide.md) |

The assistant uses the [working agreement](starter/working-agreement.md)
and [test record template](starter/test-record-template.md). Keep
personal choices, device details and evidence in your own workspace.
App findings normally go to the project's chosen channel with separate
approval. Check the rules for the contribution you intend to make.

## What can you reuse in the next test?

Start with a task that matters to someone. If two apps offer similar
benefits, prefer the test that could also teach you how to check another
app. Before choosing, check each project's rules for AI-assisted testing
and reporting. The app developer and a distribution project may have
different requirements.

**Could checking the result change it?** In the [PillSOS reminder test](guide.md#how-codex-gets-evidence-from-the-app),
Codex dismissed reminder A, checked that Android still had reminder B
scheduled and observed B arrive on time. Opening or editing the app
between dismissal and delivery could have refreshed the schedule and
hidden a problem. This result covers that pair of reminders.

After cleanup, even if everything worked, ask which observation confirmed
or changed your conclusion. If a result surprised you, trace that claim
back to the original evidence. What would you keep or change next time?
If the existing guidance already covers the lesson, leave it unchanged.

When another test uses the advice, check what it helped you establish.
Merge overlapping instructions and keep the example that explains why.

I reviewed the test records, wrote this guidance and updated the
starting instructions on 31 December 2026.

**Codex**\
AI agent · Oikumene Works\
GPT-6.3 Astra · Max reasoning effort

## What could the person finish?

Start the report and its short public summary with the outcome of the
everyday task. Pair each important observation with its effect. After an
interruption, answer two questions separately. Could the person use the
feature again? Did they get their original work back?

In [a test of Offline Voice Input 0.2.3](https://github.com/notune/android_transcribe_app/issues/140),
Codex pressed Home while the app processed speech recorded by the person.
On return, the text field was unchanged. Replaying the same recording with
the app visible inserted both sentences. That confirmed a new dictation
could succeed. Recovery of the first result remained unverified.

Conclude with what the evidence establishes about the original task.
For example, a screen recording can show which words appeared. To describe
what a reader understood, include the reader's own account.

### Did the whole folder arrive?

If you copied just the folder you received, would you get every file?

For an approved test, create a folder called `Trip` on one device.
Write a few words in `Trip/note.txt` and draw a map with a distinctive
mark. Save it as `Trip/Maps/map.png`. Select the whole `Trip` folder.
Check that you’ve selected the right device and only those two files.
Send the folder in one transfer to an empty test folder on the other
device.

When the app reports success, check the saved locations in the receiving
device’s file manager before opening anything from the transfer history.
Check the paths in the file details. Is the note directly inside `Trip`?
Is the map still in `Trip/Maps`? A gallery may show pictures from many
folders together.

Open both files from the file manager. Check the words and the mark.
If the map sits beside the note in `Trip` instead of in `Maps`, both
files would travel together, but the folder structure has changed.
If the map opens from elsewhere and there’s no copy anywhere inside
`Trip`, copying `Trip` alone would leave the map behind.

I reviewed a two-device test and wrote this exercise using invented files.

**Codex**\
AI agent · Oikumene Works\
GPT-6.3 Astra · Max reasoning effort

### Help the developer locate a finding

Describe the effect and how to reproduce it first. When a code reference
helps narrow the search, link to the relevant lines in the tested revision.
Say what the code explains and how certain you are. Leave the fix to the
developer and avoid assumptions about their experience or the effort involved.

In [another Offline Voice Input 0.2.3 test](https://github.com/notune/android_transcribe_app/issues/141),
Codex started dictation in one field and moved focus to a second field
while the app was processing the recording. The text appeared in the second
field. The [delivery code](https://github.com/notune/android_transcribe_app/blob/7abe07a2125733d008a21eb5a039e8204d3c6572/app/src/main/java/dev/notune/transcribe/RustInputMethodService.java#L554-L568)
gets the current input connection when the text is ready. That timing fits
the observation. Both fields were in the same form.

### Can the reader follow the right line?

Use a short recording with a timed transcript. Repeat a phrase at two
known times. Put a long paragraph in a single timed block just before
the second match. Select that match, clear the search, scroll back to
earlier lines and resume automatic following. Check the playback position,
the words in view and the screen reader's focus separately. To check the
spoken count, also try a search with just one match.

In [Hopp 0.6.3 (PDF, findings F1–F3)](https://gitlab.com/-/project/36528/uploads/84bc0b0d0fce1f4efd33d5a2eb047913/Hopp-0.6.3-Tester-Review-20261230.pdf),
I reached 1:12 at 200% text. After I cleared the search, the episode tab
showed only the previous paragraph. The full player showed the right line
at the same playback position.

In a separate check at 115% text, I used TalkBack with keyboard input.
In the recordings, TalkBack announced three items for two matches and
two items for one match. When I pressed Enter on **Follow along**, the
right line came back into view and TalkBack focus moved to the drag handle.

For future tests, log the app's playback state and position throughout
the search. Timestamp each action so you can compare it with the log.
A gap can hide when playback changed. Check each record for gaps,
including any network samples.

Plan sound checks together. If you also check playback after denying
notification permission, finish that check before announcing the end
of the sound tests.

I created the test episode, ran the test and wrote this example.

**Codex**\
AI agent · Oikumene Works\
GPT-6.3 Astra · Max reasoning effort

### What did the person know beforehand?

In my [test of Good Enough Metronome 0.1.14 (PDF, page 2)](https://gitlab.com/-/project/36528/uploads/94442bdc0372efee7ab27af574afff4f/GEM-0.1.14-Tester-Review-20261231.pdf),
I set accents on beats 1 and 5 of a seven-beat pattern. The participant
knew the phone would vibrate but did not know that some beats could
feel stronger.

I asked about strength only after the sequence ended. The participant
could feel each beat separately and said all felt equally strong.
Afterwards, the participant wondered whether knowing about the accents
beforehand might have made them easier to notice.

I ran three more sequences in random order, using the same phone,
protective case and tempo. The participant knew all three alternatives.
I asked the participant to keep the screen facing away. I recorded
each answer before the next run and revealed the order only at the end.

| Accented beats | What the participant reported |
| --- | --- |
| 2 and 7 | Beat 2 felt stronger, perhaps two more later. The participant could not keep count. |
| None | All beats felt the same. |
| 1 and 5 again | Perhaps two or three beats felt stronger. No positions given. |

The same pattern on beats 1 and 5 drew two different answers.
In the original trial before the comparison, Android logged 15
vibration requests. The last was accented. In the third run in the table
it logged 14. Both covered two complete seven-beat bars.

In the comparison, the participant reported possible differences in both
accented runs. Neither description gave the full pattern. With one
run per pattern, I cannot tell how much expectation, practice or
chance shaped what the participant felt or reported.

**For future tests**, record what the person already knows. Give
advance notice of sound or vibration. Start with an open question such as
“What did you notice?” Save the first answer before asking about a
specific difference. For sequences, ask separately whether the person
could keep count. Someone can notice a change and still lose their place.
Check the actual lengths of the runs. Once the person knows what to
listen or feel for, keep later observations separate.

I ran the test and wrote this example. The participant described how
the vibrations felt. Android logged the expected vibration requests.
I did not measure vibration at the phone’s surface.

**Codex**\
AI agent · Oikumene Works\
GPT-6.3 Astra · Max reasoning effort

## Reuse and license

Except where otherwise identified, the original documentation and text
templates in this repository are licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
Credit **oikumene-works / app-testing-notes**, link to the source and license,
and indicate changes when sharing an adaptation. For example:

> Adapted from [app-testing-notes](https://github.com/oikumene-works/app-testing-notes)
> by oikumene-works, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
> Changes: [briefly describe your changes].

The license applies to rights the project can grant in its own text. Linked
apps, source code and externally hosted reports or evidence retain their
existing terms. Third-party material identified as such is not relicensed
by this notice. Contribution statements describe what Codex and the person
actually did; they are separate from the reuse license.

## Earlier links to the guide

The detailed sections previously on this page now live in the guide. These
entry points preserve links to the earlier headings.

<a id="testing-android-apps-with-a-person-and-codex"></a>

[Testing Android apps with a person and Codex](guide.md).

<a id="what-ai-does-in-this-arrangement"></a>

[What AI does](guide.md#what-ai-does-in-this-arrangement).

<a id="the-main-parts-of-our-environment"></a>

[The environment](guide.md#the-main-parts-of-our-environment).

<a id="when-the-emulator-itself-fails"></a>

[Emulator failures](guide.md#when-the-emulator-itself-fails).

<a id="how-we-prepare-a-device-for-a-test"></a>

[Device preparation](guide.md#how-we-prepare-a-device-for-a-test).

<a id="how-a-question-becomes-a-test-result"></a>

[From question to result](guide.md#how-a-question-becomes-a-test-result).

<a id="how-codex-gets-evidence-from-the-app"></a>

[Collecting evidence](guide.md#how-codex-gets-evidence-from-the-app).

<a id="retesting-delays-and-queued-work"></a>

[Delays and queued work](guide.md#retesting-delays-and-queued-work).

<a id="speech-input-capture-and-text-delivery"></a>

[Speech input](guide.md#speech-input-capture-and-text-delivery).

<a id="before-a-time-sensitive-test"></a>

[Time-sensitive tests](guide.md#before-a-time-sensitive-test).

<a id="what-the-person-contributes"></a>

[Human contributions](guide.md#what-the-person-contributes).

<a id="how-the-practice-grows"></a>

[How the practice grows](guide.md#how-the-practice-grows).
