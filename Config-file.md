A config file can be used to change program behavior. A default file will be created the first time `tickrs` is launched.

### Config location
- Linux: `$HOME/.config/tickrs/config.yml`
- macOS: `$HOME/Library/Application Support/tickrs/config.yml`
- Windows: `%APPDATA%\tickrs\config.yml`

### Contents
```yml
---
# List of ticker symbols to start app with
#symbols:
#  - SPY
#  - AMD

# Use specified time frame when starting program and when new stocks are added
# Default is 1D
# Possible values: 1D, 1W, 1M, 3M, 6M, 1Y, 5Y
#time_frame: 1D

# Interval to update data from API (seconds)
# Default is 1
#update_interval: 1

# Enable pre / post market hours for graphs
#enable_pre_post: true

# Hide help icon in top right
#hide_help: true

# Hide previous close line on 1D chart
#hide_prev_close: true

# Hide toggle block
#hide_toggle: true

# Show volumes graph
#show_volumes: true

# Show x-axis labels
#show_x_labels: true

# Start in summary mode
#summary: true

# Truncate pre market graphing to only 30 minutes prior to markets opening
#trunc_pre: true
```