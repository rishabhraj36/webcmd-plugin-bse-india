# webcmd-plugin-bse-india

BSE India market commands for Webcmd.

## Install

```bash
# From local development directory
webcmd plugin install file:///Users/rishabh/Developer/clis/webcmd-plugin-bse-india

# From GitHub
webcmd plugin install github:rishabhraj36/webcmd-plugin-bse-india
```

## Commands

| Command | Type | Description |
|---------|------|-------------|
| `bse-india/quote` | JavaScript | BSE stock quote by symbol, company name, ISIN, or code |
| `bse-india/indices` | JavaScript | BSE index snapshot, including Sensex and sector indices |
| `bse-india/movers` | JavaScript | BSE gainers, losers, or top turnover securities |
| `bse-india/announcements` | JavaScript | Latest BSE corporate announcements |

## Examples

```bash
webcmd bse-india indices --limit 5 -f json
webcmd bse-india movers --type gainers --limit 5 -f json
webcmd bse-india quote RELIANCE -f json
webcmd bse-india announcements --query reliance --limit 5 -f json
```

## Development

```bash
# Install locally for development (symlinked, changes reflect immediately)
webcmd plugin install file:///Users/rishabh/Developer/clis/webcmd-plugin-bse-india

# Verify commands are registered
webcmd list | grep bse-india

webcmd bse-india indices --limit 5 -f json
webcmd bse-india movers --type gainers --limit 5 -f json
webcmd bse-india quote RELIANCE -f json
webcmd bse-india announcements --query reliance --limit 5 -f json
```
