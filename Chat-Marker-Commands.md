This is a sub-page of the main **Command Usage** page. [Click here to go back.](Home)

Key things to remember from the main page:

* Required arguments are marked with angle brackets - e.g. `<required>`
* Optional arguments are marked with square brackets - e.g. `[optional]`
* `...` - Argument consists of one or multiple words.
* All commands listed can also be used by typing **/dirtcore [command name]**.

___

### Index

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

# `/chat-marker admin <grant|revoke|set|unset>`

> # `/chat-marker admin grant <target> <marker>`
>
> ___
>
> **Permission**: `dirtcore.chatmarker.admin.grant`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<marker>` - the chat marker
>
> Grants `target` the `marker`.
>
> The following conditions must be met:
>
> * `marker` exists
> * `target` did not unlock `marker`
>
> Example: `/chat-marker admin grant AlphaConqueror default`

> # `/chat-marker admin revoke <target> <marker>`
>
> ___
>
> **Permission**: `dirtcore.chatmarker.admin.revoke`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<marker>` - the chat marker
>
> Revokes `marker` from `target`.
>
> The following conditions must be met:
>
> * `marker` exists
> * `target` did unlock `marker`
>
> Example: `/chat-marker admin revoke AlphaConqueror default`

> # `/chat-marker admin set <target> <marker>`
>
> ___
>
> **Permission**: `dirtcore.chatmarker.admin.set`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<marker>` - the chat marker
>
> Sets `marker` as the [active chat marker](Chat-Manager.md#active-chat-marker) in
> the [player data](User-Manager.md#player-data) of `target`.
>
> The following conditions must be met:
>
> * `marker` exists
> * `marker` is [available](Chat-Manager.md#available-chat-marker) for `target`
>
> Example: `/chat-marker admin set AlphaConqueror default`

> # `/chat-marker admin unset <target>`
>
> ___
>
> **Permission**: `dirtcore.chatmarker.admin.unset`  
> **Arguments**:
>
> * `<target>` - the target user
>
> Unsets the [active chat marker](Chat-Manager.md#active-chat-marker) in
> the [player data](User-Manager.md#player-data) of `target`.
>
> The following conditions must be met:
>
> * `target` has an [active chat marker](Chat-Manager.md#active-chat-marker)
>
> Example: `/chat-marker admin unset AlphaConqueror`

___

# `/chat-marker list [page|target]`

![](img/chat_marker_list.png)

The `[✔]` button can be used to set the related chat marker as
the [active chat marker](Chat-Manager.md#active-chat-marker).

> # `/chat-marker list [page]`
>
> ___
>
> **Permission**: `dirtcore.chatmarker.list.own`  
> **Arguments**:
>
> * `[page]` - the reason (**min**: 1)
>
> Lists [available chat markers](Chat-Manager.md#available-chat-marker) for the command sender.
>
> The following conditions must be met:
>
> * `target` has an [active chat marker](Chat-Manager.md#active-chat-marker)
>
> Example: `/chat-marker list`, `/chat-marker list 1`

> # `/chat-marker list <target> [page]`
>
> ___
>
> **Permission**: `dirtcore.chatmarker.list.others`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[page]` - the reason (**min**: 1)
>
> Lists [available chat markers](Chat-Manager.md#available-chat-marker) for `target`.
>
> The following conditions must be met:
>
> * `target` has an [active chat marker](Chat-Manager.md#active-chat-marker)
>
> Example: `/chat-marker list AlphaConqueror`, `/chat-marker list AlphaConqueror 1`

---

> # `/chat-marker set <marker>`
>
> ___
>
> **Permission**: `dirtcore.chatmarker.set`    
> **Arguments**:
>
> * `<marker>` - the chat marker
>
> Sets `marker` as the [active chat marker](Chat-Manager.md#active-chat-marker) in
> the [player data](User-Manager.md#player-data) of the command sender.
>
> The following conditions must be met:
>
> * `marker` exists
> * `marker` is [available](Chat-Manager.md#available-chat-marker) for the command sender
>
> Example: `/chat-marker set AlphaConqueror default`

> # `/chat-marker unset`
>
> ___
>
> **Permission**: dirtcore.chatmarker.unset
>
> Unsets the [active chat marker](Chat-Manager.md#active-chat-marker) in
> the [player data](User-Manager.md#player-data) of the command sender.
>
> The following conditions must be met:
>
> * the command sender has an [active chat marker](Chat-Manager.md#active-chat-marker)
>
> Example: `/chat-marker unset`

> # `/chat-markers`
>
> ___
>
> **Redirects to**: [/chat-marker list [page|target]](#chat-marker-list-pagetarget)
>
> Example: `/chat-markers`
