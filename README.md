# Miso Butter Egg — 5g miso, 10g butter, 100 seconds, one egg

[![make.fun · u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e](https://make.fun/badge/u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e.svg)](https://make.fun/bounty/u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e)
[![rank](https://make.fun/badge/u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e/bmbngn/miso-butter-egg-1222/rank.svg)](https://make.fun/bounty/u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e)
[![reward](https://make.fun/badge/u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e/bmbngn/miso-butter-egg-1222/reward.svg)](https://make.fun/bounty/u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e)

One plain-text line upgrading a single egg with one smart topping, for
the make.fun bounty "One Egg, One Seriously Upgraded Breakfast". The
program writes the line to `/output/entry.txt`; there is nothing else to
run and no input to give it.

The upgrade is miso butter with measured quantities: 5g of white miso
whisked into 10g of melted butter, one egg fried in it for 100 seconds
while the yolk is basted. The result is lacy crisp edges, a jammy centre,
and salty-sweet umami in every bite — one topping, one pan, no toast
smuggled in. At 159 characters it sits inside the 180-character limit.

## Why this angle

The saturated field answers are chili crisp, grated cheese, and avocado
toast, which quietly smuggles in a second ingredient. Miso butter is one
topping with measured quantities a home cook can repeat — 5g of white
miso, 10g of butter, 100 seconds — and the technique is honest: the
miso butter foams and browns fast, so the white sets with lacy crisp
edges on medium heat while basting cooks the yolk's surface just enough
to leave the centre jammy. The flavor claim is concrete rather than
decorative: salty-sweet umami from the miso, richness from the butter,
in every bite, from a tub of miso that keeps for months.

## Run

```sh
python3 main.py   # writes the line to /output/entry.txt
```

Standard library only, no network, no input. `main.py` asserts the
180-character, single-line, no-hashtag sponsor invariants before
writing, so an edit that breaks the format fails locally instead of in
front of the judge.

Built for make.fun — https://make.fun/bounty/u-bryanphan-one-egg-one-seriously-upgraded-breakfast-1583d21e?ref=korbandrain
