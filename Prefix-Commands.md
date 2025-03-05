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

> # `/prefix admin <grant|revoke|set|unset>`
>
> ___
>
> > # `/prefix admin grant <target> <prefix>`
> >
> > ___
> >
> > **Permission**: dirtcore.prefix.admin.grant  
> > **Arguments**:
> >
> > * `<target>` - the target user
> > * `<prefix>` - the prefix
> >
> > Grants `target` `prefix`.
> >
> > The following conditions must be met:
> >
> > * `prefix` exists
> > * `target` did not unlock `prefix`
> >
> > Examples: `/prefix admin grant AlphaConqueror default`
>
> > # `/prefix admin revoke <target> <prefix>`
> >
> > ___
> >
> > **Permission**: dirtcore.prefix.admin.revoke  
> > **Arguments**:
> >
> > * `<target>` - the target user
> > * `<prefix>` - the prefix
> >
> > Revokes `prefix` from `target`.
> >
> > The following conditions must be met:
> >
> > * `prefix` exists
> > * `target` did unlock `prefix`
> >
> > Examples: `/prefix admin revoke AlphaConqueror default`
>
> > # `/prefix admin set <target> <prefix>`
> >
> > ___
> >
> > **Permission**: dirtcore.prefix.admin.set  
> > **Arguments**:
> >
> > * `<target>` - the target user
> > * `<prefix>` - the prefix
> >
> > [TODO]: add reference to active prefix definition  
> > [TODO]: add reference to player data definition  
> > Sets `prefix` as the active prefix in the player data of `target`.
> >
> > The following conditions must be met:
> >
> > * `prefix` exists
> > * [TODO]: add reference to available definition
> > * `prefix` is available for `target`
> >
> > Examples: `/prefix admin set AlphaConqueror default`
>
> > # `/prefix admin unset <target>`
> >
> > ___
> >
> > **Permission**: dirtcore.prefix.admin.unset  
> > **Arguments**:
> >
> > * `<target>` - the target user
> >
> > [TODO]: add reference to active prefix definition  
> > [TODO]: add reference to player data definition  
> > Unsets the active prefix in the player data of `target`.
> >
> > The following conditions must be met:
> >
> > [TODO]: add reference to active prefix definition
> >
> > * `target` has an active prefix
> >
> > Examples: `/prefix admin unset AlphaConqueror`

> # `/prefix list [page|target]`
>
> ___
>
> ![](img/prefix_list.png)
>
> [TODO]: add reference clickable component definition  
> [TODO]: add reference to active prefix definition  
> The clickable component `[✔]` can be used to set the related prefix as the active prefix.
>
> > # `/prefix list [page]`
> >
> > ___
> >
> > **Permission**: dirtcore.prefix.list.own  
> > **Arguments**:
> >
> > * `[page]` - the reason (**min**: 1)
> >
> > [TODO]: add reference to available definition
> > Lists available prefixes for the command sender.
> >
> > The following conditions must be met:
> >
> > [TODO]: add reference to active prefix definition
> >
> > * `target` has an active prefix
> >
> > Examples: `/prefix list`, `/prefix list 1`
>
> > # `/prefix list <target> [page]`
> >
> > ___
> >
> > **Permission**: dirtcore.prefix.list.others  
> > **Arguments**:
> >
> > * `<target>` - the target user
> > * `[page]` - the reason (**min**: 1)
> >
> > [TODO]: add reference to available definition
> > Lists available prefixes for `target`.
> >
> > The following conditions must be met:
> >
> > [TODO]: add reference to active prefix definition
> >
> > * `target` has an active prefix
> >
> > Examples: `/prefix list AlphaConqueror`, `/prefix list AlphaConqueror 1`

> # `/prefix set <prefix>`
>
> ___
>
> **Permission**: dirtcore.prefix.set    
> **Arguments**:
>
> * `<prefix>` - the prefix
>
> [TODO]: add reference to active prefix definition  
> [TODO]: add reference to player data definition  
> Sets `prefix` as the active prefix in the player data of the command sender.
>
> The following conditions must be met:
>
> * `prefix` exists  
    > [TODO]: add reference to available definition
> * `prefix` is available for the command sender
>
> Examples: `/prefix set AlphaConqueror default`

> # `/prefix unset`
>
> ___
>
> **Permission**: dirtcore.prefix.unset
>
> [TODO]: add reference to active prefix definition  
> [TODO]: add reference to player data definition  
> Unsets the active prefix in the player data of the command sender.
>
> The following conditions must be met:
>
> [TODO]: add reference to active prefix definition
>
> * the command sender has an active prefix
>
> Examples: `/prefix unset`

> # `/prefixes`
>
> ___
>
> **Redirects to**: [/prefix list [page|target]](#prefix-list-pagetarget)
>
> Examples: `/prefixes`
