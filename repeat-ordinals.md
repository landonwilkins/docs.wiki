```
from talon.voice import Context, Rep, talon, generic
from user.utils import parse_words_as_integer
class MyRep(generic):
   def __call__(self, m):
       tmp = []
       if self.ctx.last_action:
           for action, rule in self.ctx.last_action:
               for i in range(self.data):
                   act = action(rule) or (action, rule)
               tmp.append(act)
       return tmp
ctx = Context(‘repeater’)
def repeat(m):
   repeat_count = parse_words_as_integer(m._words[1:])
   if repeat_count != None and repeat_count >= 1:
       repeater = MyRep(repeat_count)
       repeater.ctx = talon
       return repeater(None)
ctx.keymap({
   ‘wink’: MyRep(1),
   ‘soup’: MyRep(2),
   ‘trace’: MyRep(3),
   ‘quarr’: MyRep(4),
   ‘fypes’: MyRep(5),
   ‘repeat (0 | oh | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9)++’: repeat,
})
```

source: jsenecal (from aegis originally, see https://talonvoice.slack.com/archives/C9MHQ4AGP/p1568349057044200)

Key points are the MyRep script which avoids repeating repetition commands, and that the repeat script does not subtract one from the number of repetitions. In my usage the repetition count is the number of additional repetitions desired, not the total count. That’s what allows me to repeat a few at a time until I get close.

Feel free to merge this with other repetition scripts with other desirable functionality.

Also you’ll need to fix the include to where you have utils stored.