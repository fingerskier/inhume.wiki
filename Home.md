# inhume

### Test Implementation:
```
handler`path`

handler`path`.value

?handler`path`.value = X  // not sure if this works

handler`path`(transform)

handler`path`(transform).value
```

### How:
Template literal tags

DB = function() { return 123 }
DB.valueOf = function() { return 789 }
