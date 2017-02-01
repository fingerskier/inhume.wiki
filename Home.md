# inhume
## exectuable data notation

```
<data {attribute flibbertyghibbet} {flarn guber}
  [unnode random stuff here]
  (inline {attr 1} stuff and things)
>
```

`<>` angle brackets define a data node whose context is it's file-path + it's ancestry

`{}` braces define a nodes attributes
* attributes can be located anywhere within the node
* repeated attributes are accessible via `link`

`()` parentheses define a link to another node
* link format: url//dir.file.path/node.hierarchy|qual
 * `qual` resolves to a named attribute OR an integer indexed child node

`[]` square brackets define an unnamed, ordinal node which is accessible via `link`
