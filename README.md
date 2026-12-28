# fpp-plugin-Template
Template plugin for FPP Plugin developers

## Start here

1. Fork this repo and rename the fork for your plugin.
2. Read "High Level Requirements" at the top of the [guidelines][g], and use the
   rest as a reference while you build. Everything required is in that file.
3. Replace the template's details with your own: `pluginInfo.json` (including its
   example `dependencies` and `privacy` text), the function names in `api.php`,
   and the commands in `commands/`. Delete any files you don't use.
4. Replace this README with your own. Keep a `LICENSE` file: this one is GPLv2,
   which most FPP plugins use, but you can choose another.
5. Delete `PLUGIN_GUIDELINES.md`, `PLUGININFO_FORMAT.md` and
   `PLUGIN_SELF_REVIEW.md` from your repo. They aren't part of your plugin, and
   the links on this page always go to the current versions.
6. Run the [life-cycle test][t] on a real player. **This is required.**
7. Work through the [self-review][s]. **Strongly recommended**, above all if an
   AI assistant wrote any of the plugin.
8. [Submit your plugin][submit].

## Documents and tools

- [Plugin guidelines][g] - the rules, including privacy (§14) and the life-cycle
  test (§15). Give this to your AI assistant if you use one.
- [`pluginInfo.json` format][f] - every field explained.
- [Self-review][s] - how to find your plugin's problems before we do.
- [Privacy disclosure builder][pb] - writes the `privacy` block for you.
- [Plugin preview][pp] - shows your plugin as FPP's Plugin Manager will. Check it
  before you submit, and whenever you change `pluginInfo.json`.

[g]: https://github.com/FalconChristmas/fpp-plugin-Template/blob/master/PLUGIN_GUIDELINES.md
[t]: https://github.com/FalconChristmas/fpp-plugin-Template/blob/master/PLUGIN_GUIDELINES.md#15-test-it-on-a-real-player
[f]: https://github.com/FalconChristmas/fpp-plugin-Template/blob/master/PLUGININFO_FORMAT.md
[s]: https://github.com/FalconChristmas/fpp-plugin-Template/blob/master/PLUGIN_SELF_REVIEW.md
[pb]: https://falconchristmas.github.io/fpp-data/plugin_privacy_builder/
[pp]: https://falconchristmas.github.io/fpp-data/plugin_preview/
[submit]: https://falconchristmas.github.io/fpp-data/submit_new_plugin/
