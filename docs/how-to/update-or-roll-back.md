# Update or roll back

To move to the newest release, run:

```
daeshift --update
```

It asks first, checks out the newest release, and installs the pinned
tools again when their pins changed.

To go back to an earlier release, name it:

```
daeshift --release v0.5.0
```

daeshift can't go back further than the first release with
`daeshift --install`.
