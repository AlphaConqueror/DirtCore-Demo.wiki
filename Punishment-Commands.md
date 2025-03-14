This is a sub-page of the main **Command Usage** page. [Click here to go back.](Home)

Key things to remember from the main page:

* Required arguments are marked with angle brackets - e.g. `<required>`
* Optional arguments are marked with square brackets - e.g. `[optional]`
* `...` - Argument consists of one or multiple words.
* All commands listed can also be used by typing **/dirtcore [command name]**.

___

### Index

* [/ban \<target\> [reason...]](#ban-target-reason)
* [/ban-ip \<target\> [reason...]](#ban-ip-target-reason)
* [/history \<target\> [reason...]](#history-target-page)
* [/kick \<target\> [reason...]](#kick-target-reason)
* [/mute \<target\> [reason...]](#mute-target-reason)
* [/tempban \<target\> \<time\> \<d|h|m|s\> [reason...]](#tempban-target-time-dhms-reason)
* [/tempmute \<target\> \<time\> \<d|h|m|s\> [reason...]](#tempmute-target-time-dhms-reason)
* [/unban \<target\> [reason...]](#unban-target-reason)
* [/unban-ip \<target\> [reason...]](#unban-ip-target-reason)
* [/unmute \<target\> [reason...]](#unmute-target-reason)
* [/warn \<target\> \<reason...\>](#warn-target-reason)

___

[TODO]: Add conditions to commands

> # `/ban <target> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.ban`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[reason...]` - the reason (**default**: *Banned by staff.*)
>
> Bans `target` from the network for `reason`.
>
> Example: `/ban AlphaConqueror`, `/ban AlphaConqueror Broke the rules.`
>
> ![](img/ban.png)
>
> Related: [Ban](Punishment-Manager#ban)

> # `/ban-ip <target> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.banip`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[reason...]` - the reason for the IP ban escalation
>
> Marks the current ban of `target` as an IP ban. IP bans should only be used to escalate bans due
> to the risk of ban
> evasion. If no `reason` is provided, the reason will not be updated.
>
> Example: `/ban-ip AlphaConqueror`, `/ban-ip AlphaConqueror Ban evasion.`
>
> Related: [IP Ban](Punishment-Manager#ip-ban)

TODO: Update picture. Unmute/Unban have been moved to the hover display.
> # `/history <target> [page]`
>
> ___
>
> **Permission**: `dirtcore.history`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[page]` - the reason (**min**: 1)
>
> Displays the punishment history of `target` on `page`.
>
> Example: `/history AlphaConqueror`, `/history AlphaConqueror 5`
>
> ![](img/history.png)
> ![](img/history_history.png)

> # `/kick <target> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.kick`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[reason...]` - the reason (**default**: *Kicked by staff.*)
>
> Kicks `target` from the network for `reason`.
>
> Example: `/kick AlphaConqueror`, `/kick AlphaConqueror Broke the rules.`
>
> ![](img/kick.png)
>
> Related: [Kick](Punishment-Manager#kick)

> # `/mute <target> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.mute`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[reason...]` - the reason (**default**: *Muted by staff.*)
>
> Mutes `target` for `reason`.
>
> Example: `/mute AlphaConqueror`, `/mute AlphaConqueror Broke the rules.`
>
> ![](img/mute.png)
>
> Related: [Mute](Punishment-Manager#mute)

> # `/tempban <target> <time> <d|h|m|s> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.tempban`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<time>` - the target user (**min**: 1)
> * `<d|h|m|s>` - the time unit (**d**: days, **h**: hours, **m**: minutes, **s**: seconds)
> * `[reason...]` - the reason (**default**: *Banned by staff.*)
>
> Temporarily bans `target` from the network for `time` `d|h|m|s` for `reason`.
>
> Example: `/tempban AlphaConqueror 1 d`, `/tempban AlphaConqueror 30 d Broke the rules.`
>
> ![](img/tempban.png)
>
> Related: [Ban](Punishment-Manager#ban)

> # `/tempmute <target> <time> <d|h|m|s> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.tempmute`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<time>` - the target user (**min**: 1)
> * `<d|h|m|s>` - the time unit (**d**: days, **h**: hours, **m**: minutes, **s**: seconds)
> * `[reason...]` - the reason (**default**: *Banned by staff.*)
>
> Temporarily mutes `target` for `time` `d|h|m|s` for `reason`.
>
> Example: `/tempmute AlphaConqueror 1 d`, `/tempmute AlphaConqueror 30 d Broke the rules.`
>
> ![](img/tempmute.png)
>
> Related: [Mute](Punishment-Manager#mute)

> # `/unban <target> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.unban`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[reason...]` - the reason (**default**: *Unbanned by staff.*)
>
> Unbans `target` from the network for `reason`.
>
> Example: `/unban AlphaConqueror`, `/unban AlphaConqueror Appeal has been accepted.`
>
> Related: [Unban](Punishment-Manager#unban)

> # `/unban-ip <target> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.unbanip`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[reason...]` - the reason for the IP ban de-escalation
>
> Marks the current ban of `target` as a non-IP ban. If no `reason` is provided, the reason will not
> be updated.
>
> Example: `/unban-ip AlphaConqueror`, `/unban-ip AlphaConqueror Appeal has been accepted.`
>
> Related: [IP Unban](Punishment-Manager#ip-unban)

> # `/unmute <target> [reason...]`
>
> ___
>
> **Permission**: `dirtcore.unmute`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[reason...]` - the reason (**default**: *Unmuted by staff.*)
>
> Unmutes `target` for `reason`.
>
> Example: `/unmute AlphaConqueror`, `/unmute AlphaConqueror Appeal has been accepted.`
>
> ![](img/unmute.png)
>
> Related: [Unmute](Punishment-Manager#unmute)

> # `/warn <target> <reason...>`
>
> ___
>
> **Permission**: `dirtcore.warn`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<reason...>` - the reason
>
> Warns `target` for `reason`.
>
> Example: `/warn AlphaConqueror Broke the rules.`
>
> ![](img/warn.png)
>
> Related: [Warn](Punishment-Manager#warn)
