# Bar font

A mod for the top bar of the [Tessel](https://github.com/GloriousEggroll/tessel-desktop) desktop, for use with
tessel-mods. Tessel fixes the clock, date, song title, weather and Caps Lock mark to Noto Sans. This mod lets you
choose. Its options:

- **Follow the interface font**: use the font set in Tessel's Settings. Off at first.
- **Font**: any installed font, used while the switch above is off. At first it is Noto Sans, so nothing changes until
  you pick another. If the font is uninstalled later, the bar goes back to Noto Sans.

The bar's icons keep their own fonts. Digits get equal width where the font has them, so the bar stays still while the
clock runs. Of the fonts tried, only Comfortaa has none.

Needs a tessel-mods that knows the setting type `font`. Tested with tessel-dock 0.1.0-53. Not made or endorsed by the
Tessel project.
