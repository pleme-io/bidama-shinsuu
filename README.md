# bidama-shinsuu

shinsuu (進数): base conversion + checksums — to_hex, from_base

shinsuu (進数): a blue bidama: base conversion + checksums — to_hex, from_base

## Use

In a project's Bluefile:

```
source("bidama-shinsuu", "github:pleme-io/bidama-shinsuu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("shinsuu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/shinsuu/shinsuu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/shinsuu` with its history.
