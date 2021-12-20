## Log line for LogQL `{job="wakfu"}` looks like

```
 INFO 13:00:28,810 [AWT-EventQueue-0] (Ma:142) - [Game Log] Sánchez: +63,113 XP points.  Next level in: 787,227,089.
```

## Query
```
sum by(char) (                                                                 # separated by label char
  sum_over_time(                                                               # sum over one given range
    {job="wakfu"}                                                              # only look on wakfu logs
    |= " INFO "                                                                # filter lines containing INFO
    |= " [Game Log] "                                                          # filter lines containing [Game Log]
    |= " XP points.  Next level"                                               # filter lines containing XP related info
    | pattern " INFO <_> [<_>] (<_>) - [<_>] <char>: +<xp> XP <_> in: <nl>."   # extract values and assign to labels
    | label_format xp=`{{.xp | replace "," ""}}`                               # remove the comma from the value
    | unwrap xp [$__range]                                                     # return label xp value as query value
  )
)
```

## Result

result (xp) and labels 
- xp with sum
- char
over the given range (time)