William 10:26 PM
has anyone been able to do something to execute a command an arbitrary amount of times. for example saying 'down 5' moves the cursor down 5 lines for some arbitrary number? not sure if i have to deal with converting spelled out numbers if i try this myself
jsenecal 10:30 PM
There is a repetition package, although mine is tweaked from that.
It uses the old VoiceCode repetition commands after the command.
So “Go down fypes” moves the cursor down five lines.
For arbitrary numbers, I have a repeat command. For example “go down repeat 6”
Or “go down repeat one two” to move down 12 lines.
Since repetition as its own command, it can be applied to any other commands. My version is tweaked so as to not repeat repetition commands.
So I can say “go down fypes fypes soup” to move down 12 lines. And I can pause between repetition commands to see how much further I need to move the cursor.
William 11:06 PM
ok good idea i will look into that
jsenecal 11:13 PM
Let me know if you need the patch so that repetition commands don’t repeat previous repetition commands. I found it very handy that repetition commands repeat the previous non-repetition command. That saves me from having to do an exact count ahead of time, which is tedious, instead I just repeat five at a time until it gets close enough to count at a glance.
:+1:
1

I got that patch from aegis originally, but no point in asking him to come up with it again. He has enough to do!


