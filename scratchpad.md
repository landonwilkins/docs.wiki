Q:

> Do you have a basic example of what to type in the repl to test a voice command
> something that notifies 'hi' when I say 'foo'
> Talon started up and says that it's ready


A:
> if you want to test a phrase at the repl as if you spoke it, engine.mimic("phrase here".split()) is the easiest way i know of

---

Q:
> Is there a way for tap.register to register only for a certain app?

A:
> 

Dylan Chong 11:30 PM
Is there a way for tap.register to register only for a certain app?

aegis:talon: 11:46 PM
not at this time - but what are you trying to do? you can check which app is active inside the tap callback
Dylan Chong 11:49 PM
basically assigning a keyboard shortcut to do what a voice command will d
do*
aegis:talon: 11:50 PM
newapi has a whole hotkey subsystem that supports all the same context stuff. in the meantime, just check the active app in your tap.
Dylan Chong 11:55 PM
:thumbsup:  how can you do this outside a context?
aegis:talon: 11:56 PM
from talon import ui

if ui.active_app().bundle == 'com.apple.TextEdit':
    ....
(edited)

---

