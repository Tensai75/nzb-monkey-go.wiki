This section defines which search engines are used in which order.

The following serach engines are available:

- **`nzbindex`**
- **`nzbking`**
- **`binsearch`**
- **`binsearch_alternative`**
- **`directsearch`**

## Example:

```
[SEARCHENGINES]
nzbindex =  1
nzbking =  2
binsearch =  3
binsearch_alternative = 3
directsearch = 4
```

The number defines the priority of the search engine. Allowed values are 0-9.

`1` is highest priority and `9` is lowest priority.

`0` disables the search engine.

The search engines are searched in the order of their priority number. More than 1 search engine with the same priority number is allowed. In this case the search engines with same priority number are searched in the listed order.
