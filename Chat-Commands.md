This is a sub-page of the main **Command Usage** page. [Click here to go back.](Home)

Key things to remember from the main page:

* Required arguments are marked with angle brackets - e.g. `<required>`
* Optional arguments are marked with square brackets - e.g. `[optional]`
* `...` - Argument consists of one or multiple words.
* All commands listed can also be used by typing **/dirtcore [command name]**.

___

### Index

* [/chat-marker \<admin|list|set|unset\>](#chat-marker-adminlistsetunset)
    * [/chat-marker admin \<grant|revoke|set|unset\>](#chat-marker-admin-grantrevokesetunset)
        * [/chat-marker admin grant \<target\> \<marker\>](#chat-marker-admin-grant-target-marker)
        * [/chat-marker admin revoke \<target\> \<marker\>](#chat-marker-admin-revoke-target-marker)
        * [/chat-marker admin set \<target\> \<marker\>](#chat-marker-admin-set-target-marker)
        * [/chat-marker admin unset \<target\>](#chat-marker-admin-unset-target)
    * [/chat-marker list [page|target]](#chat-marker-list-pagetarget)
        * [/chat-marker list [page]](#chat-marker-list-page)
        * [/chat-marker list \<target\> [page]](#chat-marker-list-target-page)
    * [/chat-marker set \<marker\>](#chat-marker-set-marker)
    * [/chat-marker unset](#chat-marker-unset)
* [/chat-markers](#chat-markers)

___

## `/chat-marker <admin|list|set|unset>`

___

## `/chat-marker admin <grant|revoke|set|unset>`

___

### `/chat-marker admin grant <target> <marker>`

**Permission**: dirtcore.chatmarker.admin.grant  
**Arguments**:

* `<target>` - the target user
* `<marker>` - the chat marker

Grants `target` the chat marker `marker`.

The following conditions must be met:

* `marker` exists
* `target` did not unlock `marker`

Examples: `/chat-marker admin grant AlphaConqueror default`

___

### `/chat-marker admin revoke <target> <marker>`

**Permission**: dirtcore.chatmarker.admin.revoke  
**Arguments**:

* `<target>` - the target user
* `<marker>` - the chat marker

Revokes the chat marker `marker` from `target`.

The following conditions must be met:

* `marker` exists
* `target` did unlock `marker`

Examples: `/chat-marker admin revoke AlphaConqueror default`

___

### `/chat-marker admin set <target> <marker>`

**Permission**: dirtcore.chatmarker.admin.set  
**Arguments**:

* `<target>` - the target user
* `<marker>` - the chat marker

[TODO]: add reference to active chat marker definition  
[TODO]: add reference to player data definition  
Sets `marker` as the active chat marker in the player data of `target`.

The following conditions must be met:

* `marker` exists  
  [TODO]: add reference to available definition
* `marker` is available for `target`

Examples: `/chat-marker admin set AlphaConqueror default`

___

### `/chat-marker admin unset <target>`

**Permission**: dirtcore.chatmarker.admin.unset  
**Arguments**:

* `<target>` - the target user

[TODO]: add reference to active chat marker definition  
[TODO]: add reference to player data definition  
Unsets the active chat marker in the player data of `target`.

The following conditions must be met:

[TODO]: add reference to active chat marker definition

* `target` has an active chat marker

Examples: `/chat-marker admin unset AlphaConqueror`

___

## `/chat-marker list [page|target]`

![](img/chat_marker_list.png)

___

### `/chat-marker list [page]`

**Permission**: dirtcore.chatmarker.list.own  
**Arguments**:

* `[page]` - the reason (**min**: 1)

[TODO]: add reference to available definition
Lists available chat markers for the command sender.

The following conditions must be met:

[TODO]: add reference to active chat marker definition

* `target` has an active chat marker

Examples: `/chat-marker list`, `/chat-marker list 1`

___

### `/chat-marker list <target> [page]`

**Permission**: dirtcore.chatmarker.list.others  
**Arguments**:

* `<target>` - the target user
* `[page]` - the reason (**min**: 1)

[TODO]: add reference to available definition
Lists available chat markers for `target`.

The following conditions must be met:

[TODO]: add reference to active chat marker definition

* `target` has an active chat marker

Examples: `/chat-marker list AlphaConqueror`, `/chat-marker list AlphaConqueror 1`

___

### `/chat-marker set <marker>`

**Permission**: dirtcore.chatmarker.set    
**Arguments**:

* `<marker>` - the chat marker

[TODO]: add reference to active chat marker definition  
[TODO]: add reference to player data definition  
Sets `marker` as the active chat marker in the player data of the command sender.

The following conditions must be met:

* `marker` exists  
  [TODO]: add reference to available definition
* `marker` is available for the command sender

Examples: `/chat-marker admin set AlphaConqueror default`

___

### `/chat-marker unset`

**Permission**: dirtcore.chatmarker.unset

[TODO]: add reference to active chat marker definition  
[TODO]: add reference to player data definition  
Unsets the active chat marker in the player data of the command sender.

The following conditions must be met:

[TODO]: add reference to active chat marker definition

* the command sender has an active chat marker

Examples: `/chat-marker unset`

___

### `/chat-markers`

**Redirects to**: [/chat-marker list [page|target]](#chat-marker-list-pagetarget)

Examples: `/chat-markers`

___
