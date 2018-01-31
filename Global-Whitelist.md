# About this Feature

Global Whitelist is a set of commands for **unblocking** specific commands/modules that have been **globally disabled**, but only for specific groups of users, channels, and servers. Unblocking a command or module will still respect local permissions.

## Intended Usage

1. Create a new whitelist
2. Add members to the whitelist
3. Add commands and modules to the whitelist

## Utility Commands

Some utility commands exist to help you manage your whitelists:

- Permissions Module: **GlobalWhitelist** Group
  - Create a new whitelist
  - Rename a whitelist
  - Delete a whitelist
  - Add or remove a user, channel, or server to a whitelist
  - Clear all members from a whitelist
  - List names for all whitelists
  - List all members (users, channels, and servers) for a whitelist
- Permissions Module: **GlobalUnblock** Group
  - Add (unblock) or remove a command for a whitelist
  - Add (unblock) or remove a module for a whitelist
  - Remove a command from all whitelists
  - Remove a module from all whitelists
  - Clear all unblocked commands and modules from a whitelist
  - List all unblocked commands and modules, along with how many whitelists have access
  - List all unblocked commands and modules for a whitelist
- Permissions Module: **ResetPermissions** Group
  - Clear all unblocked commands and modules from all whitelists
  - Delete all whitelists, and optionally, delete all members and unblocked commands/modules

## Convenience Commands

For your convenience, the following commands also exist:

- Permissions Module: **GlobalWhitelist** Group
  - Add members in bulk to a whitelist
  - List all whitelists for which a user, channel, or server is a member
  - List all whitelists for which a given command or module is unblocked
  - List all whitelists through which a given command or module is unblocked for a given member
  - Check if a specific user, channel, or server is a member of a given whitelist
  - List all members AND all unblocked commands/modules for a given whitelist
  - Enable/Disable a whitelist. When disabled, the whitelist is ignored by the unblocker. Every new whitelist is automatically enabled.
- Permissions Module: **GlobalUnblock** Group
  - Unblock commands/modules in bulk for a whitelist
  - Check if a given command or module is unblocked for a given member
  - List all unblocked commands/modules for a given user, channel, or server
