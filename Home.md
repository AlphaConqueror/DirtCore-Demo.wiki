# THIS WIKI IS WIP.

# Overview

#### Arguments:

* `<required>` - You **must** specify this argument when running the command.
* `[optional]` - You do not need to specify this argument, a default will be used if not given.
* `...` - Argument consists of one or multiple words.

#### Options:

* `--option` - Option is used as a flag: true if present, false if not.
* `--option <argument>` - Option supplies an argument. The argument **must** be specified.

All commands listed can also be used by typing **/dirtcore [command name]**.  
Command usage is printed to the console/chat whenever invalid arguments are provided. **Simply
typing /dirtcore** will
list all commands a user has permission to use.

### Managers

Managers specific operations of the same category.

* [Chat Manager](Chat-Manager)
* [Limit Manager](Limit-Manager)
* [Messaging Manager](Messaging-Manager)
* [Punishment Manager](Punishment-Manager)
* [Restrict Manager](Restrict-Manager)
* [User Manager](User-Manager)
* [Verification Manager](Verification-Manager)

### [General Commands](General-Commands)

General commands are used to operate DirtCore functions.

* [/dc](General-Commands#discord)
* [/dirtcore [command name]](General-Commands#dirtcore-command-name)
* [/discord](General-Commands#discord)
* [/store](General-Commands#store)
* [/vote](General-Commands#vote)
* [/vote claim](General-Commands#vote-claim)
* [/vote stats [target]](General-Commands#vote-stats-target)

### Chat Commands

Commands to manage chat related operation.

#### [Chat Marker Commands](Chat-Marker-Commands)

Commands to manage chat marker related operation.

* [/chat-marker admin \<grant|revoke|set|unset\>](Chat-Marker-Commands#chat-marker-admin-grantrevokesetunset)
    * [/chat-marker admin grant \<target\> \<marker\>](Chat-Marker-Commands#chat-marker-admin-grant-target-marker)
    * [/chat-marker admin revoke \<target\> \<marker\>](Chat-Marker-Commands#chat-marker-admin-revoke-target-marker)
    * [/chat-marker admin set \<target\> \<marker\>](Chat-Marker-Commands#chat-marker-admin-set-target-marker)
    * [/chat-marker admin unset \<target\>](Chat-Marker-Commands#chat-marker-admin-unset-target)
* [/chat-marker list [page|target]](Chat-Marker-Commands#chat-marker-list-pagetarget)
    * [/chat-marker list [page]](Chat-Marker-Commands#chat-marker-list-page)
    * [/chat-marker list \<target\> [page]](Chat-Marker-Commands#chat-marker-list-target-page)
* [/chat-marker set \<marker\>](Chat-Marker-Commands#chat-marker-set-marker)
* [/chat-marker unset](Chat-Marker-Commands#chat-marker-unset)
* [/chat-markers](Chat-Marker-Commands#chat-markers)

#### [Prefix Commands](Prefix-Commands)

Commands to manage prefix related operation.

* [/prefix admin \<grant|revoke|set|unset\>](Prefix-Commands#prefix-admin-grantrevokesetunset)
    * [/prefix admin grant \<target\> \<prefix\>](Prefix-Commands#prefix-admin-grant-target-prefix)
    * [/prefix admin revoke \<target\> \<prefix\>](Prefix-Commands#prefix-admin-revoke-target-prefix)
    * [/prefix admin set \<target\> \<prefix\>](Prefix-Commands#prefix-admin-set-target-prefix)
    * [/prefix admin unset \<target\>](Prefix-Commands#prefix-admin-unset-target)
* [/prefix list [page|target]](Prefix-Commands#prefix-list-pagetarget)
    * [/prefix list [page]](Prefix-Commands#prefix-list-page)
    * [/prefix list \<target\> [page]](Prefix-Commands#prefix-list-target-page)
* [/prefix set \<prefix\>](Prefix-Commands#prefix-set-prefix)
* [/prefix unset](Prefix-Commands#prefix-unset)
* [/prefixes](Prefix-Commands#prefixes)

### [Limit Commands](Limit-Commands)

Commands to manage limits.

* [/limit admin \<add|bypass|edit|entry|remove\>](Limit-Commands#limit-admin-addbypasseditentryremove)
    * [/limit admin add \<block|rule\>](Limit-Commands#limit-admin-add-blockrule)
        * [/limit admin add \<block\> \<rule\> \<amount\>](Limit-Commands#limit-admin-add-block-rule-amount)
        * [/limit admin add \<rule\> \<amount\>](Limit-Commands#limit-admin-add-rule-amount)
    * [/limit admin bypass [target]](Limit-Commands#limit-admin-bypass-target)
    * [/limit admin edit \<block\> <reason|rule>](Limit-Commands#limit-admin-edit-block-reasonrule)
        * [/limit admin edit \<block\> reason remove](Limit-Commands#limit-admin-edit-block-reason-remove)
        * [/limit admin edit \<block\> reason set \<reason\>](Limit-Commands#limit-admin-edit-block-reason-set-reason)
        * [/limit admin edit \<block\> rule remove \<rule\>](Limit-Commands#limit-admin-edit-block-rule-remove-rule)
        * [/limit admin edit \<block\> rule set \<rule\> \<amount\>](Limit-Commands#limit-admin-edit-block-rule-set-rule-amount)
    * [/limit admin entry remove \<blockPos\> [world]](Limit-Commands#limit-admin-entry-remove-blockpos-world)
    * [/limit admin remove [block]](Limit-Commands#limit-admin-remove-block)
* [/limit details [block]](Limit-Commands#limit-details-block)
* [/limit entries [block]](Limit-Commands#limit-entries-block)
* [/limit list [page|target]](Limit-Commands#limit-list-pagetarget)
    * [/limit list [page]](Limit-Commands#limit-list-page)
    * [/limit list \<target\> [page]](Limit-Commands#limit-list-target-page)

### [Punishment Commands](Punishment-Commands)

Commands to create or update punishments.

* [/ban \<target\> [reason...]](Punishment-Commands#ban-target-reason)
* [/ban-ip \<target\> [reason...]](Punishment-Commands#ban-ip-target-reason)
* [/history \<target\> [reason...]](Punishment-Commands#history-target-page)
* [/kick \<target\> [reason...]](Punishment-Commands#kick-target-reason)
* [/mute \<target\> [reason...]](Punishment-Commands#mute-target-reason)
* [/tempban \<target\> \<time\> \<d|h|m|s\> [reason...]](Punishment-Commands#tempban-target-time-dhms-reason)
* [/tempmute \<target\> \<time\> \<d|h|m|s\> [reason...]](Punishment-Commands#tempmute-target-time-dhms-reason)
* [/unban \<target\> [reason...]](Punishment-Commands#unban-target-reason)
* [/unban-ip \<target\> [reason...]](Punishment-Commands#unban-ip-target-reason)
* [/unmute \<target\> [reason...]](Punishment-Commands#unmute-target-reason)
* [/warn \<target\> \<reason...\>](Punishment-Commands#warn-target-reason)
