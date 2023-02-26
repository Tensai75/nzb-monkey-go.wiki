In this section the categories with the corresponding regular expression can be placed.

This is only required if `[GENERAL]` -> `categorizer` is set to `auto`.

## Example:

```
[CATEGORIZER]
series = "(s\d+e\d+|s\d+ complete)"
movies = "(x264|xvid|bluray|720p|1080p|untouched)"
```

On the left side of the equals sign is the category name and on the right side is the regular expression to test the title for.

Several categories can be defined. The regular expression of the categories will be tested in the listed order and the category name of the first matching regular expression is used.
