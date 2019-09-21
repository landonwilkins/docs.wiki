# Can Talon listen and execute noise commands while speech is off?

**TL;DR:** Yes! That's the default behavior. Try saying `talon sleep`, then [making a popping sound](https://www.youtube.com/watch?v=VMNsU7rrjRI) when your mouse is over something you want to click.

---

👋Hi! Preface: I'm a Talon noob, so take my answers with a grain of salt.

> [Is it] possible to disable speech completely but keep the noises feature?

Yes. Are you using https://github.com/dwiel/talon_community ?

If so, say `talon sleep`, then click something by [making a popping sound](https://www.youtube.com/watch?v=VMNsU7rrjRI).

> Right now I noticed that when I disable speech from the menu (or from the code), it is still listening to commands (for the wake up command I guess?)

**Noise commands work while speech is off.**

However, noise commands do **not** appear in:
- History window (still only see `talon sleep`)
- `~/.talon/talon.log`
- `~/.talon/last_phrase`

---

Related question in Slack backlog ([come say hi in Talon Slack!](https://join.slack.com/t/talonvoice/shared_invite/enQtMjUzODA5NzQwNjYzLTY1NzZjNzM4NjVhZjZhYWFlNmZkYmU2YzE2ZjQxZjcyMTgwNDk5NDg2YzhmZDRmNmEwYThkODEyYjY4ZGZmODE)):
- [Question](https://talonvoice.slack.com/archives/C9MHQ4AGP/p1568129757036700):
     > is there a way to disable talon noise ? i would like to add a toggle like "talon sleep" just for the noise input.
- Answer:
     > In pop.py, you can
     > `from talon import voice` at the top
     > And later in on_pop or on_noise, you can add:
     > `if not voice.talon.enabled: return`

Related code:
- Pop to click: [noise/pop.py](https://github.com/dwiel/talon_community/blob/master/noise/pop.py#L12)
- Toggle speech: [misc/speech_toggle.py](https://github.com/dwiel/talon_community/blob/master/misc/speech_toggle.py#L55)
- Toggle eye control: [misc/eye_control.py](https://github.com/dwiel/talon_community/blob/master/misc/eye_control.py#L8-L10)

Bonus:
- See other noises at https://noise.talonvoice.com

---

**How could Talon more clearly communicate that noises remain active, even when speech is toggled off?**


🤔Ideas:
- Add a comment in [misc/speech_toggle.py](https://github.com/dwiel/talon_community/blob/master/misc/speech_toggle.py)
  - > \# n.b: noises (e.g: \~pop\~ to click) remain active, even when speech is toggled off.
        \# also remember noises don't show up in the history window or ~/.talon/talon.log.
- Display noises in command History window
  - Possibly... in a "Noises" tab? Separate window? Dunno.
- Display a "noises still active" notification when toggling speech
  - That'd probably get annoying after a while though, so maybe opt-in for these tips. Also, persistence for which tips the user has completed/acknowledged.
- `~/.talon/talon.noise.log` / `~/.talon/last_noise`
- `help noise`
```
from os import system
from talon.voice import Context

ctx = Context("noise")
ctx.keymap({
    # TODO: download example sounds from https://noise.talonvoice.com
    #       into ~/.talon/example_noises/pop.mp3
    #       or... ~/.talon/example_noises/pop.json # { name: "Pop", mp3_path: "path/to/pop.mp3" }
    #       or... ~/.talon/contexts/noise/assets/...
    # `curl --silent https://noise.talonvoice.com/noises | jq '[.sounds | .[] | { name, desc, path: ("http://noise.talonvoice.com" + .preview.path) }]'`
    "pop": lambda _: (
        system("say The following popping sound is bound to mouse click"),
        system("play ~/.talon/example_noises/pop.mp3"),
    ),
})
```
- ?