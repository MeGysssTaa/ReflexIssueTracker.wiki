# Table of Lag Statuses in Reflex
| Name           | Lower LP Bound   | Higher LP Bound | General Violations Multiplier | Description   |
| -------------- | ---------------- | --------------- | ----------------------------- | ------------- |
| **Hasty**          | 1                | 8               | 1.25                          | Player's behavior is suspiciously smooth. Likely because of some hacks/mods/other software that affects client tick rate (e.g. Timer).
| **OK**             | 9                | 26              | 1.00                          | The client is ticking as it is meant to. Completely no lag-related false positives or bugs appear.
| **Minor La**g      | 27               | 39              | 0.80                          | Some packets might be a little bit not in time. Might be a very minor, barely noticeable lag, without serious gameplay or checking bugs.
| **Noticeable Lag** | 40               | 57              | 0.69                          | Easily noticeable lag which interrupts the gameplay a bit, and which is the reason of some common false positives.
| **Vivid Lag**      | 58               | 78              | 0.37                          | The gameplay is observably interrupted, it is often difficult to fight against non-lagging players. Heavy checks affects start appearing.
| **Extreme Lag**    | 79               | ∞               | 0.20                          | A player seems to be really desperate if they are trying to play with such lag. 9999 FPs/s, the gameplay is entirely ducked, and so are the checks.