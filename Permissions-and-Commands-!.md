Meta-Permissions

zpermissions.* — All-inclusive permission. Given to ops by default.
zpermissions.player.* — All /permissions player commands
zpermissions.group.* — All /permissions group commands
zpermissions.rank — Use of all rank commands
zpermissions.rank.* — Allows rank commands on all tracks
zpermissions.rank.<track> — Allows rank commands on a specific track
General Permissions

zpermissions.player.view — /permissions player read-only management commands
zpermissions.player.manage — /permissions player management commands
zpermissions.player.chat — /permissions player chat commands
zpermissions.group.view — /permissions group read-only management commands
zpermissions.group.manage — /permissions group management commands
zpermissions.group.chat — /permissions group chat commands
zpermissions.list — /permissions list command
zpermissions.check — /permissions check command
zpermissions.check.other — /permissions check on other players
zpermissions.inspect — /permissions inspect command
zpermissions.inspect.other — /permissions inspect on other players
zpermissions.diff — /permissions diff command
zpermissions.search — /permissions search command
zpermissions.mygroups — /permissions mygroups command
zpermissions.reload — /permissions reload command
zpermissions.refresh — /permissions refresh command
zpermissions.export — /permissions export command
zpermissions.import — /permissions import command
zpermissions.purge — /permissions purge command
Rank Permissions

zpermissions.promote — /promote command
zpermissions.promote.* — Allows /promote on all tracks
zpermissions.promote.<track> — Allows /promote on a specific track
zpermissions.demote — /demote command
zpermissions.demote.* — Allows /demote on all tracks
zpermissions.demote.<track> — Allows /demote on a specific track
zpermissions.setrank — /setrank command
zpermissions.setrank.* — Allows /setrank on all tracks
zpermissions.setrank.<track> — Allows /setrank on a specific track
zpermissions.unsetrank — /unsetrank command
zpermissions.unsetrank.* — Allows /unsetrank on all tracks
zpermissions.unsetrank.<track> — Allows /unsetrank on a specific track
Notification Permissions

zpermissions.notify.* — Receives all notifications.
zpermissions.notify.rank — Receives all rank command notifications.
zpermissions.notify.promote — Receives all /promote notifications.
zpermissions.notify.demote — Receives all /demote notifications.
zpermissions.notify.setrank — Receives all /setrank notifications.
zpermissions.notify.unsetrank — Receives all /unsetrank notifications.
zpermissions.notify.expiration — Receives temporary membership expiration notifications.
For zpermissions.notify.rank (and related permissions) to work, the config.yml option rank-admin-broadcast must be set to false.