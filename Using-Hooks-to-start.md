# About Hooks
More convenient to manage all commands and events


## Make First
1. The first step, import the CHLINE client:
> ```py
> from CHRLINE import *
> from CHRLINE.hooks import HooksTracer
> ```

2. Instantiate the client
> ```py
> cl = CHRLINE(useThrift=True)
> ```
> You will get a Url and Qrcode picture, login it on your LINE mobile


3. Instantiate the hooks
> ```py
> tracer = HooksTracer(
>     cl,  # main account
>     prefixes=["/"],  # cmd prefixes
> )
> ```

4. Instantiate the fetch Operation Event
> ```py
> class OpHook(object):
>     @tracer.Operation(25)
>     def sendMessage(self, op, cl):
>         msg = op[20]
>         pass
> ```

5. Instantiate the fetch Content Event
> ```py
> class ContentHook(object):
>     @tracer.Content(0)
>     def TextMessage(self, msg, cl):
>         text = msg.get(10)
>         self.trace(msg, self.HooksType['Command'], cl)
> ```

6. Instantiate the fetch Command Event
> ```py
> class NormalCmd(object):
>     @tracer.Command(ignoreCase=True)
>     def hi(self, msg, cl):
>         cl.replyMessage(msg, "Hi!")
> ```

7. Instantiate the trace bot
> ```py
> tracer.run()
> ```
