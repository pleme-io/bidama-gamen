# bidama-gamen

gamen (画面): screen — what a program shows: the WCAG contrast of two colors, a theme of tokens resolved for light or dark, and styled text put on the terminal

gamen (画面): a blue bidama: screen — what a program shows

## Use

In a project's Bluefile:

```
source("bidama-gamen", "github:pleme-io/bidama-gamen", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("gamen", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/gamen/gamen.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/gamen` with its history.
