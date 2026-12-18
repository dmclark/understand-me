# Understand Me

A browser prototype exploring how dictation, conversational repair, and separately confirmed text lessons could make writing easier while preserving meaning and voice.

**This is a simulated interaction prototype, not a speech-recognition service.** All recognition, editing, and spoken replies are scripted. It does not evaluate recognition or language-model quality, and it is not a production application. There is no hosted live service.

## Watch the demonstration

The 33-second silent walkthrough shows a proposed draft being accepted, a misheard correction repaired by spelling, undo, and a misheard “no” that leaves a lesson unsaved. All text and interactions are fictional and scripted; no microphone or live AI is involved.

https://github.com/user-attachments/assets/2bc21d0e-80e4-4ed6-8bc5-4dbd1e7b978e

## Open the prototype

Download this repository using GitHub's **Code → Download ZIP**, extract it, and open `index.html` in a modern browser. Alternatively, clone the repository and open the same file. No installation, build, server, account, or API key is required; the file includes all styles, scripts, and sample content and can run offline.

Start with **Shape a draft**, then try **Repair a misunderstanding** and **Confirm a lesson**. Each guided example starts fresh. Use **Reset demo** to clear the current session.

The interface adapts to narrow screens. Keyboard users can tab between controls and activate buttons with Enter or Space. If the browser denies clipboard access, **Copy draft** shows selectable text for manual copying.

## Explore the loop

- **Shape a draft:** simulate a spoken note, accept or discard the proposed wording, and switch to Discuss to correct it.
- **Repair a misunderstanding:** simulate a correction that is itself misheard, spell it out, review the change, and undo it.
- **Confirm a lesson:** propose the sample naming lesson, simulate a spoken confirmation or a misheard rejection, and save or reject it with a separate action. Inspect and remove saved lessons, then simulate another note to compare the result.
- Type exact replacement wording as a fallback. Copy exports only the accepted draft.

Each guided example resets the demo. All state, including explicitly saved demo lessons, lives only in memory and disappears on reset or reload. Only the sample naming lesson affects the scripted next note; custom lessons can be inspected and removed but are not interpreted.

## The design keeps editing separate from learning

Dictate adds content; Discuss repairs or questions it. Proposed wording does not replace the accepted draft until the user accepts it. A misunderstood correction prompts clarification, and typed replacement wording provides a fallback. Copy exports only accepted text, never a pending proposal or lesson.

A draft correction does not authorize lasting learning. Proposed lessons show their exact wording and scope. Neither a simulated spoken confirmation nor a misheard rejection saves a lesson; only the separate **Save this lesson** action does. Saved demo lessons can be inspected and removed. They remain session-only, so this prototype does not demonstrate cross-session learning.

ElevenLabs Scribe is the intended sole recognizer for a future live exploration, with a separate conversational text model and speech output. None is connected here, and GPT-Live is excluded. The text-model and speech-output providers remain undecided. Improved recognition of unfamiliar language is a goal, not an established capability; this prototype demonstrates no acoustic adaptation.

## Privacy and limitations

The application makes no network requests and uses no microphone, audio playback or recording, telemetry, cookies, browser storage, or backend. Drafts and demo lessons stay in the page's memory and disappear on reset, reload, or close. Copying a draft explicitly places accepted text on the system clipboard; the manual-copy fallback does so only when the user copies it.

The sample content is fictional. Use sample text when reporting problems; do not submit personal transcripts, credentials, or sensitive writing in issues or pull requests. A future live service would require a separate review of provider data handling, retention, costs, and access controls.

## Contributing to this prototype

The application is one file: `index.html`. Edit it and reopen or reload it in a browser. There are no dependencies or build steps. Keep recognition and speech output simulated; real provider integration and hosting are outside the current scope.

Before proposing a change, try the affected guided examples and check:

- Accepted text stays unchanged until a proposal is accepted; discard and undo work.
- A misheard correction can be repaired without saving a lesson.
- Spoken replies cannot save lessons; explicit save and removal work, and reload clears them.
- Typed text is displayed literally, and copying excludes pending proposals.
- The layout remains usable at desktop and narrow widths, including keyboard operation.

Include reproduction steps and the expected behavior in a GitHub issue or pull request. Screenshots may help, but use fictional content. Do not commit `.amp/`, `.env` files, credentials, or browser session files.

## License and publication status

No open-source license has been selected yet. Public repository visibility alone does not grant an open-source license to reuse or redistribute the code. Licensing must be settled before presenting this as an open-source release.

This preparation does not enable GitHub Pages, add deployment workflows, or connect providers. Publishing changes and deploying a public demo are separate actions.
