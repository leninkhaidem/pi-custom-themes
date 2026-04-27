# pi-custom-themes

Custom themes for the [pi coding assistant](https://github.com/badlogic/pi-mono).

## Included themes

- `catppuccin-mocha`
- `cyberpunk`
- `dracula`
- `gruvbox`
- `high-contrast-dark`
- `nord`
- `soft-light`
- `tokyo-night`

## Install

```bash
pi install git:github.com/leninkhaidem/pi-custom-themes
```

Then select a theme from `/settings`, or set it directly in `~/.pi/agent/settings.json`:

```json
{
  "theme": "cyberpunk"
}
```

## Update

```bash
pi update
```

## Package contents

Pi discovers the JSON theme files from the `themes/` directory via this package manifest:

```json
{
  "pi": {
    "themes": ["./themes"]
  }
}
```
