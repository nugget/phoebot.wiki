Phoebot will notify individual users or channels whenever a new release of
Minecraft or PaperMC is released or made available on our [hosting provider].
You can control this behavior by subscribing or unsubscribing in a channel or
private message window.  This tagged command works like this:

```
subscribe <source> <product> [ optional recipient ]
```

So, for example, in the `#chatter` window you could say:

```
@Phoebot subscribe server.pro paper @here

@Phoebot subscribe papermc paper

@Phoebot subscribe server.pro vanilla
```

This would add a subscription to that specific channel, and whenever a new
version is detected Phoebot will send a message to the channel tagged to the
optional recipient `@here`

You can turn this off by issuing an `unsubscribe` command.

You can see what subscriptions exist for a channel by using the `list
subscriptions` command.

We will be adding more sources and products over time, including things like
popular data packs and add-ons.