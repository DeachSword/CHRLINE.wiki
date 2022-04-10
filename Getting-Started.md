There will be an update soon

API version: `v2.0.0-b5`

# Download API
## Use PyPi
We have [PyPi](https://pypi.org/project/CHRLINE/) that makes it easy for you to use the **pip** command to download.
```
pip install CHRLINE
```
or
```py
python -m pip install CHRLINE
```
It will automatically download the necessary modules


## use Github
You can also clone this Github repository, \
but you have to **install all required modules manually**

And you can check all required modules in **setup.py** (may be missing :p)


# Make First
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

4. Write Hooks
will update...