# v2.0.0

We added **DummyThrift** to support Thrift \
If you want use thrift, you must start the CHRLINE client with the `useThrift` parameter

```py
cl = CHRLINE(..., useThrift=True)
```

This will make the API return an Object instead of a Dict \
So you have to change the code to suit it!

```py
opType = op[3]  # useThrift=False

opType = op.type  # useThrift=True
```

new version with or without use Thrift both can get data

```py
opType = cl.checkAndGetValue(op, 'type', 3)
```
