# webrtc
Smart WebRTC Muter  A Chrome Extension that automatically silences notification sounds (Slack pings, email dings, random beeps) while you are in an active WebRTC call — without muting the actual voices in the call.  If you're on Google Meet and Slack decides to ping you, this extension shuts that down. But your meeting audio stays crystal clear.
Why this exists

Anyone who multitasks during calls knows the problem:
You're speaking, listening, screensharing — then suddenly DING! Slack wants attention.

This extension detects WebRTC activity in the tab through low-level audio API patching. While you're in a call:

Media streams tied to the call stay audible

Short HTML audio notifications get muted

Web Audio API beeps are suppressed

You keep the conversation, lose the noise.

What it does
Feature	Works?
Detect when a tab is in a WebRTC call	✔
Mute notification audio during calls	✔
Never mute call voices	✔
Toggle on/off from popup	✔
Saves your preference persistently	✔
Built fully in Manifest V3 without CSP violations	✔
How it works (short version)

The extension injects two scripts into every page:

contentScript.js (isolated world)
Acts as a bridge between popup UI and page.

patcher.js (main world)
Monkey-patches RTCPeerConnection, HTMLMediaElement.play, and AudioContext to detect calls and mute notification sounds only when calls are active.

Think of it as a smart audio firewall that activates when voices are detected.

Usage

Load the extension in Chrome:

Visit chrome://extensions

Enable Developer Mode

Click Load unpacked

Select the repo folder

Open the popup
You’ll see a toggle labeled Smart Mute.

Join a WebRTC call (Meet, Teams, Jitsi, Zoom Web, etc.)

Background notification sounds get muted automatically.

You can disable Smart Mute anytime from the popup.

Folder structure
