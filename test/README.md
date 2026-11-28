# Test scanners

Scanners used to test Gage itself. They are hidden from listings.

`parent` requires `child`, so installing `parent` installs `child`. A scan
with both runs the `child` task first, and the `parent` task counts the notes
that the `child` task wrote.

```shell
gage scanner install test/parent
gage scan -s parent -s child
```
