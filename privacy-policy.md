# Privacy Policy — LLM Context Bridge

LLM Context Bridge · last updated 27 November 2026 · applies to version 1.1.x

> Moving a conversation between assistants makes no network requests and needs no account: your conversation goes from your browser to the AI assistant you choose, and nowhere else. The extension contacts Sixteen Bridges only if you sign in and use bubbles (below). It has no analytics or tracking.

## What it reads

When you click an assistant in the extension's panel, it reads the text of the conversation on the page you're on: ChatGPT, Claude, Gemini, Perplexity or Grok. It reads text only, not images, files or attachments, and it reads nothing until you click.

## What it stores, and for how long

To carry the conversation to a new tab, it saves one handoff item in the extension's local storage on your device: the conversation text with a short handoff note, which assistant it is for, and the time. The new tab removes the item as soon as it picks it up. Handoffs older than 30 seconds are ignored and removed. If the new tab never loads, the item stays on your device until your next transfer replaces it or you remove the extension.

If you sign in, it also keeps your sign-in session (access and refresh tokens) in the extension's local storage until you sign out, and the last list of your bubbles (titles and previews, not full text) in session storage, which Chrome clears when it closes. Inserting a bubble in a new tab stores only that bubble's id for a moment, removed when the tab picks it up.

If you have signed in, the panel also has a Save as bubble button and an Insert bubble list. Those are the only other things that read the page or contact Sixteen Bridges, and they run only when you click.

## Bubbles (optional)

Bubbles need a free Sixteen Bridges account; moving a chat does not. You sign in through the same sign-in page as the Sixteen Bridges website, using our sign-in service (`lhoaehepgmmqlltutgos.supabase.co`), and Chrome asks you to allow the extension to reach api.sixteenbridges.com when you first do.

- **What is sent when you choose Save as bubble:** the title, the page title, the text of the conversation, the address of the chat page, and the name of the assistant it came from. Nothing is sent until you click Save, and the first time the extension tells you so.
- **What is requested when you list, search or insert a bubble:** your list of bubbles (without their text), your search words, and the text of the one bubble you insert. Only the extension's background process contacts Sixteen Bridges; the pages you use it on never do.
- **Network requests:** contacting the sign-in service or api.sixteenbridges.com happens when you sign in, refresh tokens, or use bubbles.
- **Where it is kept:** in your Sixteen Bridges account, as plain text (not end-to-end encrypted). It is private to your account: only you, and anyone you choose to share a bubble with, can see it. We don't use it to train models, and we don't sell it or share it beyond what you share yourself. See the [Sixteen Bridges privacy policy](https://sixteenbridges.com/privacy) for how the account is handled.
- **Deleting:** delete a bubble on sixteenbridges.com/bubbles. A deleted bubble stays restorable for 7 days, then is removed for good.
- **Insert:** a bubble you insert is stored briefly with its target and send flag in local storage until the new tab picks it up, or stays if the tab never loads. It is pasted into the assistant you pick, and from then on is handled under that assistant's own privacy policy. It is added to the message box and not sent unless you turn on Also send.
- **Sign-out:** signing out removes session tokens from this browser; to revoke access on the server, use Disconnect in your account settings.

## Your clipboard

On Gemini, the extension copies the conversation to your clipboard and pastes it from there, which replaces whatever you had copied. On the other sites it only uses the clipboard if it can't paste into the page directly, and then it shows a note asking you to paste.

## Where your conversation goes

Only to the assistant you pick. The extension opens that assistant's website in a new tab, pastes the conversation in and sends it as a message. From then on it is handled under that assistant's own privacy policy, the same as anything you type there yourself.

## Permissions

- **Storage**, to hold the handoff item and sign-in session described above.
- **Identity**, to sign you in to your Sixteen Bridges account. It is used only when you click Sign in.
- **Access to api.sixteenbridges.com and the Sixteen Bridges sign-in service**, asked for when you first sign in (not at install), to save, list and insert bubbles.
- **Access to chatgpt.com, chat.openai.com, claude.ai, gemini.google.com, perplexity.ai and grok.com**, to read the conversation on the page you leave and paste it into the page you go to. It does not run on any other site.

## What it doesn't do

- No analytics, tracking or advertising.
- No selling or sharing of data with anyone.
- No account needed to move a chat. An account is only for bubbles.
- No code loaded from the internet.

## Chrome Web Store

The use of information received from Google APIs will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Changes

If a future version changes any of this, this page will change first, with a new date at the top. Version 1.1.0 added the optional bubbles feature described above.

## Contact

Questions about privacy: use the support tab on the [Chrome Web Store listing](https://chromewebstore.google.com/detail/bnhhfhomnkpabjchaekdjlagimphdhfl).

## This website

The Sixteen Bridges website and accounts have their [own privacy policy](https://sixteenbridges.com/privacy).
