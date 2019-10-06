Q:
> How to test a voice command in the repl?

A:
> `engine.mimic("phrase here".split())`

---

Q:
> Is there a way for tap.register to register only for a certain app?

> [In order to assign a keyboard shortcut to do what a voice command will do]

A:
> 

Dylan Chong:
Is there a way for tap.register to register only for a certain app?

aegis:
not at this time - but what are you trying to do? you can check which app is active inside the tap callback

aegis:
newapi has a whole hotkey subsystem that supports all the same context stuff. in the meantime, just check the active app in your tap.

Dylan Chong:
:thumbsup:  how can you do this outside a context?

aegis:
```
from talon import ui

if ui.active_app().bundle == 'com.apple.TextEdit':
    ....
```

---

Q:
> Is it possible to change the volume threshold for noise recognition? If something like this is possible, I’m wondering if it would make hiss still usable even with a fan in the room, as long as I’m willing to hiss louder than usual, for instance

A:
> Not with the current noise input.
> It might work if you turn your mic volume lower.

---

Q:

A:

---

I'm wondering how to do stuff with undocumented APIs like the cron api
specifically I'm interested in starting and stopping timers, I saw that talon.cron has a cancel method, but I'm not sure how to use it (I tried nothing :))

aegis:talon: 5:04 PM
job = cron.after('1s', func)
cron.cancel(job)
job = cron.interval('1s', func)
cron.cancel(job)
maddog 5:05 PM
ahhh passing the job into cancel... thanks
was there a way for me to figure this out on my own from python reflection/inspection? I tried using the repl to look at the cron object, but I didn't understand much (edited) 
anonfunc 5:31 PM
@maddog:
>>> from inspect import signature
>>> signature(cron.cancel)
<Signature (job:talon.cron.Job) -> None>
I've got a "stubs.py" in my repo which I use to dump .pyi files for the talon modules (stubbed out functions with just signature/type information so that PyCharm completes)

---

maddog Yesterday at 5:39 PM
another question, has anyone made a reusable webview picker? like homophones but reusable from other scripts?

2 replies

anonfunc  11 hours ago
I did a small extraction of the popup code from homophones because I thought I'd have more uses for it, but I didn't really run with it.

maddog  11 hours ago
maybe I'll take a whack at it, thanks

---

i see (), |, and [] notation in the help context. i’m guessing parentheses are required command qualifiers, [] = optional command qualifiers that improve interpretation

is this correct?
what is the recommended most complete resource available currently for learning the community command set?
aegis:talon: 10:50 PM
| is alternate. () is group of alternate
[] is optional

---

i just downloaded the community repo to my user folder and want to reset the rest of the user folder (remove all my changes over the last 2 years, setting it back to default)

how can i do this?
priggins 9:36 PM
I think you want to just manually remove all unwanted scripts from the folder, putting them somewhere besides .talon/user. Taking everything out of user except the fresh community repo download is probably your best bet for a fresh start

aegis: Talon is designed so you can delete the entire .talon directory and restart talon and it will recreate everything but your user scripts

---

Vinicius Santos 8:40 AM
hi, I am starting to use

talon, I would like to know if It is normal To get no sound output after launching talon


aegis:talon: 9:46 AM
No sound output means audio ducking is happening with the builtin engine

There’s a setting in system preferences, I think in accessibility -> dictation

---

Paul J 7:44 PM
My Talon stopped working on Windows, yet perfectly works in Mac. When I go through Parallels to windows the cursor moves back and forth, moving to the place where I am looking at just for a millisecond and then moving back to the place where it was. I tried to record that with OBS with 60fps but it doesn't capture the problem. Any ideas?:disappointed:
aegis:talon: 7:50 PM
Have you tried restarting everything?
If the cursor moves back I don’t think talon’s doing that

I’d guess something else on your computer is moving the cursor. Parallels could even be doing it
Also you can capture that with a phone camera or something
I stopped using parallels a long time ago. I’ve found VMware fusion generally more reliable. There are a few things you can look into...
- The guest cursor mode. Sometimes there’s a “gaming mode” that captures the cursor differently.
- Whether the guest is using USB tablet input
- Whether it happens with a different guest, like another copy of Windows or an Ubuntu live CD. You could try one of the Internet Explorer VMs from Microsoft.
- If you’ve installed or run any new software recently.
- If parallels has had any updates recently.
- Reinstalling the Guest Additions in your VM as those affect cursor movement

---

I recommend minimizing the number of single word commands you have
“copy that” seems common

---

community has apps/webpages.json which is loaded by chrome.py
Example:
{
    "yahoo": "https://www.yahoo.com/",
    "facebook": "https://www.facebook.com/"
}
which allows for:
- new tab yahoo
- new tab facebook
but chrome.py scopes to the browser not globally

---


aegis:talon: 11:01 AM
Pipeline is roughly:
Audio comes in from mic
We detect speech has started and stopped using a Voice Activity Detector
We take the speech and run an acoustic model, or encoder on it, and a language/command model, or decoder, on that.
The output of this is words that represent dictation and commands. We take the commands and execute them. Dictation is just a special command that types all of its words.

At any point talon can tell the decoder to recognize a new command graph
But right now that will take effect at the earliest at the next utterance (utterance is a group of audio where you pause, talk, then pause) (edited) 
So if we want to do “dictate until over”, that looks like:
Grammar 1:
say <dgndictation> [over]
Grammar 2:
<dgndictation>
over
During the say, if [over] wasn’t detected, you need to swap the entire grammar out with one that has only dictation and over commands
Then the over command swaps it back for the main grammar
That sounds trivial in a special case, but is much harder in a general case
There’s more than just the say command. There are dozens of commands that expect dictation. To do it like this you’d need to special case them all to swap to their own version of the specialized grammar
To do this inside talon in a generalized case without replicating a bunch of specially made grammars is even harder
As I basically need to unravel the entire command graph when you paused and generate an entirely original command graph that is every reachable state from your paused position
With dragon, anyway. With wav2letter, who knows. Maybe we can add a simple mode that tries appending speech to the previous command graph until we hit a valid end state :)
In that case say would type nothing until you said over (edited) 
There’s another potential option, which is to special case “dictation like” commands, and build a whole subsystem for making them resumable
I’ve thought about this a great deal and the easiest thing for now is to not implement it

---

Do you have verbose debugging running?

Jim 12:10 PM
I don't think so
aegis:talon: 12:10 PM
Find debug.py and turn on all the flags
Then tail the talon log and say period and look for the p.end line