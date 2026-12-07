# What You'd Do With Your Last $100

[![make.fun](https://make.fun/badge/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574.svg)](https://make.fun/c/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574/dickynuroctavian/makefun-last100/rank.svg)](https://make.fun/c/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574/dickynuroctavian/makefun-last100/reward.svg)](https://make.fun/c/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574)

Entry for the [make.fun](https://make.fun) bounty
**"What You'd Do With Your Last $100"**
([competition page](https://make.fun/c/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574)).

## The brief

One line of at most 280 characters: exactly what you would spend your last $100 on and why — concrete, honest, understood on one read.

## The line

> I'd spend my last $100 on a second-hand espresso machine, because if I'm going broke, I'm going broke caffeinated, employable, and selling lattes back to the neighbours by Friday.

(179 characters; limit 280.)

## How it works

`main.ts` (Node 22, standard library only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and
checks the gate limit itself before writing, so a local run surfaces
problems before submit.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
