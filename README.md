# Understand Me

Understand Me explores whether talking through a draft can make writing easier while keeping the writer’s meaning and voice.

## How this grows out of Sayloom

Our work on [Sayloom](https://github.com/dmclark/sayloom) has focused on helping the writer review and repair text from Voiceitt before using it elsewhere. Sayloom receives Voiceitt’s finished text, without the original speech. AI is already part of that work, with a focus on recovering intended words while keeping changes small and uncertain interpretations open to review.

After substantial work on Sayloom, the owner still found the effort of getting accurate, grammatical writing unsatisfactory. That prompted a broader question: could talking through the wording get us to the intended result with less manual editing?

Understand Me explores that possibility. The writer could dictate, explain a misunderstanding, and discuss a revision with an editor that helps turn the intended meaning into readable sentences. A more accurate first transcript would be welcome, but the exploration does not depend on matching Voiceitt’s recognition first. What matters is the effort needed to reach writing the owner is happy to use.

We carry forward Sayloom’s emphasis on the writer’s authority, reviewable changes, and explicit permission before remembering a correction. Understand Me is a separate project, not a Sayloom integration or a decision to replace it. Its design does not assume Sayloom’s interface, delivery scripts, or access to saved corrections and private history.

## Why explore Scribe?

ElevenLabs Scribe would turn speech into text, including corrections and discussion. It is the sole speech recognizer in this exploration; GPT-Live is excluded.

Using Scribe lets us explore a different recognition path alongside conversational editing, rather than only repairing Voiceitt’s finished text. Its support for supplying important words, such as project names, may help with familiar terms. That gives us something concrete to try, without assuming it understands everything the writer means.

A separate conversational editor would work with the whole draft and the discussion around it. Its job is to propose readable wording, preserve meaning, and ask when something is unclear. Scribe’s optional wording edits would start switched off so those decisions have one clear owner.

This is a choice to explore, not evidence that Scribe is better than other recognizers. Supplying important words or remembering writing preferences does not establish that it adapts to your voice or will improve on unfamiliar language.

## What using it would look like

Start with one short, real writing task. Dictate a passage, then switch explicitly to discussion when you want to explain or change something. The editor would propose a revision and give brief spoken replies, with changed wording read aloud on request. If your intent is unclear, it should ask rather than quietly decide for you.

You could accept a revision, undo it, or clarify again. If speech keeps getting a correction wrong, you could type it or stop with the last accepted draft. The draft would stay in a temporary workspace until you choose to copy it elsewhere; nothing would be sent to another application automatically.

A correction would apply only to the current session. If you wanted a lesson to carry into later sessions, you would review its exact wording and use a separate **Save this lesson** action. Spoken agreement alone would not save it, because the recognizer could mishear that too. Saved lessons would be visible and removable.

## What we hope to learn

Ordinary use should help answer a few practical questions: Does the draft sound like you? Does talking through a misunderstanding help? Is the result worth the effort of dictating, checking, and correcting it?

There is no benchmark or scripted repetition planned. Improvement on unfamiliar language remains a question, not a promised result. The experience of a real writing task would help us decide whether to continue, change the approach, or stop.

## Where the project stands

This repository contains documentation only. The [approved design](https://ampcode.com/artifacts/scribe-exploration-brief-133f88ff-156a-4f3b-a3fc-9e38eaade815?version=1) describes the proposed experience in more detail; implementation and live use still need separate approval, including providers, costs, microphone access, and data handling. Recording and retained audio remain excluded.

There is nothing to install or run yet. Web versus native and the providers for conversational editing and spoken replies remain undecided. Project working guidance lives in [AGENTS.md](AGENTS.md).
