Below are the design decisions which led us to chose behaviours of different objects:

If someone is making a request that impact just one Object's state,
then it is a core behaviour. If a request would impact more than one Object's state,
then it is a higher-level use case.

For example the following action changes state of two objects:

```
from.transfer(to, amount)
```

It would be better to have some kind of Aggregate object or Service object:

```
transfer(from, to, amount)
```