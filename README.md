# fastfetch pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [fastfetch](https://github.com/fastfetch-cli/fastfetch). It shows the pimpmyrice onigiri as the logo, recolored from the active theme, and colors the keys and title to match.

## Set up

```bash
pimp module install fastfetch
```

On every theme apply the module writes two files to `$XDG_CONFIG_HOME/fastfetch`, which defaults to `~/.config/fastfetch`. It runs on Linux only.

- `pimp-logo.txt` is the logo, drawn with half-block characters in truecolor. It needs a terminal with 24-bit color.
- `config.jsonc` is a full fastfetch config that loads the logo. Installing the module backs up an existing config to `config.jsonc.bkp`.

To change the layout, edit `templates/config.jsonc.j2` in the module folder.

`templates/pimp-logo.txt.j2` is generated from the sprite in the core repository's `brand/` folder. Regenerate it there instead of editing it.
