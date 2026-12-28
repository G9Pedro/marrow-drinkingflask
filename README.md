# Drinking Flask (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Drinking Flask in the game](./docs/cover.webp)

![tooltip flask](./docs/tooltip-flask.webp)
<!-- /pictures -->

A flask that carries several potions and stews. Each time you drink from it, one of them is picked at random.
For vanilla Minecraft `26.4.1`, written in Blood for [Marrow](https://marrowmc.com).

> **Unofficial port:** an independent Marrow port of
> [ThePotatoArchivist/DrinkingFlask](https://github.com/ThePotatoArchivist/DrinkingFlask) (commit
> `2125c5c91346fa1693d539dbcedbc60783a100e9`, MIT). It is not made by, endorsed by, or affiliated with the upstream
> author or Mojang Studios.

## How to use

- **Craft** a flask: an iron ingot, three leather or rabbit hide and a honeycomb. With phantom membranes instead of
  leather you get the phantom flask, whose tooltip shows what is inside.
- **Fill:** hold a drink in the other hand and right click, or click the drink and the flask onto each other in the
  inventory. The empty bottle or bowl comes back.
- **Drink:** right click and hold. One stored drink takes effect.

A flask holds 16 places. Potions and milk take two.

## What goes in

Potions, honey bottles, milk buckets, ominous bottles, mushroom stew, rabbit stew, beetroot soup and suspicious stew.
Drinks from other mods are refused: this port could not give their effects, and they would be lost.

## Differences

Advancements and statistics for the drink inside do not count. A drink whose behaviour a data pack or command changed
gets its food, potion and status effects, but no other consume effects. [`PARITY.md`](./PARITY.md) has the full
comparison.

## Install

In the Marrow launcher, or `marrow add drinkingflask`.

## Status

Tested with `marrow test`, `marrow check --strict-wiring`, `marrow pack`, a compile and a short fuzz.
Its in-game test, [`tests/e2e/drinkingflask.json`](./tests/e2e/drinkingflask.json), passes in the real Minecraft 26.4.1.

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream Drinking Flask textures, icon, text and recipes: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
