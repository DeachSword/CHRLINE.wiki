# About Hooks
More convenient to manage all commands and events


## Make First
### 1. The first step, import the CHLINE client:
> ```py
> from CHRLINE import *
> from CHRLINE.hooks import HooksTracer
> ```


### 2. Instantiate the client
> ```py
> cl = CHRLINE(useThrift=True)
> ```
> You will get a Url and Qrcode picture, login it on your LINE mobile


### 3. Instantiate the hooks
> ```py
> tracer = HooksTracer(
>     cl,  # main account
>     prefixes=["/"],  # cmd prefixes
> )
> ```
use HooksTracer to create a new Hooks


### 4. Instantiate the detect Operation Event
> ```py
> class OpHook(object):
>     @tracer.Operation(26)
>     def sendMessage(self, op, cl):
>         msg = op.message
>         self.trace(msg, self.HooksType["Content"], cl)
> ```
create a new event in Hook, when event detect, excute bind function
ex. Operation 26 is detect other message, excute sendMessage


### 5. Instantiate the detect Content Event
> ```py
> class ContentHook(object):
>     @tracer.Content(0)
>     def TextMessage(self, msg, cl):
>         text = msg.text
>         self.trace(msg, self.HooksType['Command'], cl)
> ```
create a new Message content event in Hook, when event detect, excute bind function
ex. Content 0 is text message, excute function TextMessage 


### 6. Instantiate the detect Command Event
> ```py
> class NormalCmd(object):
>     @tracer.Command(ignoreCase=True)
>     def hi(self, msg, cl):
>         cl.replyMessage(msg, "Hi!")
> ```
create a new Command event in Hook, when event detect, excute bind function
ex. message is `hi`,bot can excute function hi to reply you `Hi!`


### 7. Instantiate the trace bot
> ```py
> tracer.run()
> ```

## Code preview
> ```py
> from CHRLINE import *
> from CHRLINE.hooks import HooksTracer
>
> cl = CHRLINE(useThrift=True)
>
> tracer = HooksTracer(
>     cl,  # main account
>     prefixes=["/"],  # cmd prefixes
> )
>
> class OpHook(object):
>     @tracer.Operation(26)
>     def sendMessage(self, op, cl):
>         msg = op.message
>         self.trace(msg, self.HooksType["Content"], cl)
>
> class ContentHook(object):
>     @tracer.Content(0)
>     def TextMessage(self, msg, cl):
>         text = msg.text
>         self.trace(msg, self.HooksType['Command'], cl)
>
> class NormalCmd(object):
>     @tracer.Command(ignoreCase=True)
>     def hi(self, msg, cl):
>         cl.replyMessage(msg, "Hi!")
>
> tracer.run()
> ```

# How to use
Ex. send `hi` in line, bot will detect the message and reply you `Hi!`

