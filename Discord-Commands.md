Phoebot can do many clever things on the Discord chat server.

#### Time Conversion Helper

Any time you write a date/time string in Discord, if it follows this strict
format, Phoebot will helpfully follow up with time conversions to several other
time zones which are relevant to our server users.  This makes it easier and
less error-prone to announce upcoming server events.

Just include a date-time in this form in your Discord message:

```
2019-05-25 14:45 CDT
```

The time must be in 24-hour "military" form.  Most popular time zones are
supported. If yours is not, please open [an issue] here on Github describing what
you need.  The time does not need to be alone on a line, it can be contained
within a longer message and the conversion will still work.

Phoebot also has support for the custom time zones "SYDNEY" and "BRISBANE" to
allow for special-handling of our favorite Australian users.

It looks like this when you use the feature:

[[images/time-format-example.png]]

[an issue]: https://github.com/nugget/phoebot/issues
