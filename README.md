# Blower 96

**The telephone that lives in your web browser.**

![Blower 96 on its teal desktop, offline and waiting for Setup](screenshot.png)

Blower 96 is a complete SIP phone in ONE (1) HTML file. No install disks. No setup wizard. No drivers. Put it on a web page, open it in Safari or Chrome, and start dialing.

This is version 1.1. It is 343K and fits on a floppy four times over!

**[Try it at blower96.com](https://blower96.com)** ~ [User's Guide](https://blower96.com/users-guide.html) ~ [Meet the team](https://blower96.com/meet-the-team.html)

## What it does

- Makes AND takes real phone calls
- Genuine dot-matrix display, 16 characters by 2 lines
- Touch tones, mute, hold and transfer
- Call log, plus a phone book with 8 speed-dial buttons
- Works with Asterisk, FreeSWITCH and SignalWire, with the settings for each in Help
- Line monitor shows every SIP message, for the nosy, and copies them with the private parts covered up
- The whole keyboard is a keypad: digits dial, Enter calls or answers, Escape hangs up
- Every beep, ring and squeal is made on the spot. There are no sound files
- When something goes wrong, it says what happened, then what to do, in a plain sentence

What it does not do: more than one call at a time, video, call waiting, conference calls, or a transfer where you talk to the other person first.

Blower 96 is not a phone company. You bring the SIP line.

## What you need

- A web browser: Safari or Chrome
- A microphone
- An `https://` address to keep the file on
- A SIP line that speaks secure WebSocket (`wss://`), with a certificate the browser trusts

## Getting started

1. Put `blower96.html` on a web server at an `https://` address. That is the whole install.
2. Open it and click **Setup**. Pick your phone system. Type your username, password, and server.
3. Under **Emergency calls**, tick where the phone is used. The phone will not go online until you do.
4. Click **Go online**. Allow the microphone when the browser asks. Listen for the squeal.

Stuck? Click Help, then Phone Tips. The [User's Guide](https://blower96.com/users-guide.html) has the rest.

## Emergency calls

Emergency calls may not work from this phone.

Blower 96 passes your call to your phone system. It cannot promise that an emergency call will get through, or that help will know where you are. Keep another phone handy, and ask whoever runs your phone system what happens when somebody dials an emergency number from this line.

- The phone sends an emergency number to your phone system like any other number. It adds no location.
- If an emergency call is not made, is not answered or is cut off, the phone says so at once and tells you to use another phone.
- Never dial an emergency number to test anything.

[Emergency calls and the law](https://blower96.com/emergency-calls.html) explains what the phone does, what to ask, and what the rules say, with links to the official pages. It is not legal advice.

## Privacy

Blower 96 does not phone home. Your call log, phone book and settings stay in your browser. Passwords are kept only if you tick the box, and then they are stored unencrypted. Your SIP provider may keep its own records.

One thing does go out. When a call is set up, the phone asks a STUN server how the other end can reach it. The one filled in belongs to Google, and it learns your internet address, though not who you call or what is said. Change it or empty it in Setup, under Getting through firewalls.

## When it misbehaves

Nothing fails quietly. The status bar says what is wrong, and the Line monitor keeps a line beginning "Problem:" for whoever looks later.

To report trouble, open the **Line monitor**, click **Copy everything**, leave "Cover up the private parts first" ticked, and paste the result into an issue.

If the phone says something you do not understand, that is a bug in the sentence. Quote it exactly as written and we will fix the sentence or fix the phone.

## Building it

You do not have to. `blower96.html` is the whole phone, and you can open it and read it.

## Under the hood

- One file of 350,839 bytes. About 245K of it is JsSIP. The phone itself, with its markup and styles, is the rest.
- No framework and no build step to use it. One script, one closure, a handful of variables and one function that redraws the window from them.
- Nothing a caller, a server or a person types is ever read as HTML.
- The display is a canvas of 95 by 17 dots with its own 5 by 7 character set.

The long version, for the Martas and the nerds, is in [llms-full.txt](https://blower96.com/llms-full.txt). The [Brand Guidelines](https://blower96.com/brand-guidelines.html) cover how it should look and sound.

## Credits

Built on [JsSIP](https://jssip.net) 3.13.9, used under the MIT license.

```
================================================================
  Blower 96 is a division of the Chemung Internet Friends.
  Your local internet friends.            https://chemung.net
  With love from the Blower team.
================================================================
```
