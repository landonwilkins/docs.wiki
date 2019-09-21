Q:

> Do you have a basic example of what to type in the repl to test a voice command
> something that notifies 'hi' when I say 'foo'
> Talon started up and says that it's ready


A:
> if you want to test a phrase at the repl as if you spoke it, engine.mimic("phrase here".split()) is the easiest way i know of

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

A:

