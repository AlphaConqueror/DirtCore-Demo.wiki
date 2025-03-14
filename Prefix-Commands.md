This is a sub-page of the main **Command Usage** page. [Click here to go back.](Home)

Key things to remember from the main page:

* Required arguments are marked with angle brackets - e.g. `<required>`
* Optional arguments are marked with square brackets - e.g. `[optional]`
* `...` - Argument consists of one or multiple words.
* All commands listed can also be used by typing **/dirtcore [command name]**.

___

### Index

* [/prefix admin \<grant|revoke|set|unset\>](#prefix-admin-grantrevokesetunset)
    * [/prefix admin grant \<target\> \<prefix\>](#prefix-admin-grant-target-prefix)
    * [/prefix admin revoke \<target\> \<prefix\>](#prefix-admin-revoke-target-prefix)
    * [/prefix admin set \<target\> \<prefix\>](#prefix-admin-set-target-prefix)
    * [/prefix admin unset \<target\>](#prefix-admin-unset-target)
* [/prefix list [page|target]](#prefix-list-pagetarget)
    * [/prefix list [page]](#prefix-list-page)
    * [/prefix list \<target\> [page]](#prefix-list-target-page)
* [/prefix set \<prefix\>](#prefix-set-prefix)
* [/prefix unset](#prefix-unset)
* [/prefixes](#prefixes)

___

# `/prefix admin <grant|revoke|set|unset>`

> # `/prefix admin grant <target> <prefix>`
>
> ___
>
> **Permission**: `dirtcore.prefix.admin.grant`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<prefix>` - the prefix
>
> Grants `target` the `prefix`.
>
> The following conditions must be met:
>
> * `prefix` exists
> * `target` did not unlock `prefix`
>
> Example: `/prefix admin grant AlphaConqueror default`

> # `/prefix admin revoke <target> <prefix>`
>
> ___
>
> **Permission**: `dirtcore.prefix.admin.revoke`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<prefix>` - the prefix
>
> Revokes `prefix` from `target`.
>
> The following conditions must be met:
>
> * `prefix` exists
> * `target` did unlock `prefix`
>
> Example: `/prefix admin revoke AlphaConqueror default`

> # `/prefix admin set <target> <prefix>`
>
> ___
>
> **Permission**: `dirtcore.prefix.admin.set`  
> **Arguments**:
>
> * `<target>` - the target user
> * `<prefix>` - the prefix
>
> Sets `prefix` as the [active prefix](Chat-Manager.md#active-prefix) in
> the [player data](User-Manager.md#player-data) of `target`.
>
> The following conditions must be met:
>
> * `prefix` exists
> * `prefix` is [available](Chat-Manager.md#available-prefix) for `target`
>
> Example: `/prefix admin set AlphaConqueror default`

> # `/prefix admin unset <target>`
>
> ___
>
> **Permission**: `dirtcore.prefix.admin.unset`  
> **Arguments**:
>
> * `<target>` - the target user
>
> Unsets the [active prefix](Chat-Manager.md#active-prefix) in
> the [player data](User-Manager.md#player-data) of `target`.
>
> The following conditions must be met:
>
> * `target` has an [active prefix](Chat-Manager.md#active-prefix)
>
> Example: `/prefix admin unset AlphaConqueror`

---

# `/prefix list [page|target]`

![](img/prefix_list.png)

The `[✔]` button can be used to set the related prefix as
the [active prefix](Chat-Manager.md#active-prefix).

> # `/prefix list [page]`
>
> ___
>
> **Permission**: `dirtcore.prefix.list.own`  
> **Arguments**:
>
> * `[page]` - the reason (**min**: 1)
>
> Lists [available prefixes](Chat-Manager.md#available-prefix) for the command sender.
>
> The following conditions must be met:
>
> * `target` has an [active prefix](Chat-Manager.md#active-prefix)
>
> Example: `/prefix list`, `/prefix list 1`

> # `/prefix list <target> [page]`
>
> ___
>
> **Permission**: `dirtcore.prefix.list.others`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[page]` - the reason (**min**: 1)
>
> Lists [available prefixes](Chat-Manager.md#available-prefix) for `target`.
>
> The following conditions must be met:
>
> * `target` has an [active prefix](Chat-Manager.md#active-prefix)
>
> Example: `/prefix list AlphaConqueror`, `/prefix list AlphaConqueror 1`

---

> # `/prefix set <prefix>`
>
> ___
>
> **Permission**: `dirtcore.prefix.set`    
> **Arguments**:
>
> * `<prefix>` - the prefix
>
> Sets `prefix` as the [active prefix](Chat-Manager.md#active-prefix) in
> the [player data](User-Manager.md#player-data) of the command sender.
>
> The following conditions must be met:
>
> * `prefix` exists
> * `prefix` is [available](Chat-Manager.md#available-prefix) for the command sender
>
> Example: `/prefix set AlphaConqueror default`

> # `/prefix unset`
>
> ___
>
> **Permission**: dirtcore.prefix.unset
>
> Unsets the [active prefix](Chat-Manager.md#active-prefix) in
> the [player data](User-Manager.md#player-data) of the command sender.
>
> The following conditions must be met:
>
> * the command sender has an [active prefix](Chat-Manager.md#active-prefix)
>
> Example: `/prefix unset`

> # `/prefixes`
>
> ___
>
> **Redirects to**: [/prefix list [page|target]](#prefix-list-pagetarget)
>
> Example: `/prefixes`
