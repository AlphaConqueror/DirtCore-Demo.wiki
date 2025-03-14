This is a sub-page of the main **Command Usage** page. [Click here to go back.](Home)

Key things to remember from the main page:

* Required arguments are marked with angle brackets - e.g. `\<required\>`
* Optional arguments are marked with square brackets - e.g. `[optional]`
* `...` - Argument consists of one or multiple words.
* All commands listed can also be used by typing **/dirtcore [command name]**.

___

### Index

* [/limit admin \<add|bypass|edit|entry|remove\>](#limit-admin-addbypasseditentryremove)
    * [/limit admin add \<block|rule\>](#limit-admin-add-blockrule)
        * [/limit admin add \<block\> \<rule\> \<amount\>](#limit-admin-add-block-rule-amount)
        * [/limit admin add \<rule\> \<amount\>](#limit-admin-add-rule-amount)
    * [/limit admin bypass [target]](#limit-admin-bypass-target)
    * [/limit admin edit \<block\> <reason|rule>](#limit-admin-edit-block-reasonrule)
        * [/limit admin edit \<block\> reason remove](#limit-admin-edit-block-reason-remove)
        * [/limit admin edit \<block\> reason set \<reason\>](#limit-admin-edit-block-reason-set-reason)
        * [/limit admin edit \<block\> rule remove \<rule\>](#limit-admin-edit-block-rule-remove-rule)
        * [/limit admin edit \<block\> rule set \<rule\> \<amount\>](#limit-admin-edit-block-rule-set-rule-amount)
    * [/limit admin entry remove \<blockPos\> [world]](#limit-admin-entry-remove-blockpos-world)
    * [/limit admin remove [block]](#limit-admin-remove-block)
* [/limit details [block]](#limit-details-block)
* [/limit entries [block]](#limit-entries-block)
* [/limit list [page|target]](#limit-list-pagetarget)
    * [/limit list [page]](#limit-list-page)
    * [/limit list \<target\> [page]](#limit-list-target-page)

___

# `/limit admin <add|bypass|edit|entry|remove>`

> # `/limit admin add <block|rule>`
>
> ---
>
> > # `/limit admin add <block> <rule> <amount>`
> >
> > ___
> >
> > **Permission**: `dirtcore.limit.admin.add`  
> > **Arguments**:
> >
> > * `<block>` - the block
> > * `<rule>` - the [rule](Limit-Manager.md#rules)
> > * `<amount>` - the amount of blocks (**min**: 1)
> >
> > Limits the amount of `block` to `amount` that can be placed in the context of `rule`.
> >
> > The following conditions must be met:
> >
> > * `block` must not be [empty](General-Definitions.md#empty-block)
> > * `block` must not be [limited](Limit-Manager.md#limited-block)
> >
> > Example: `/limit admin add minecraft:dirt GLOBAL 1`
>
> > # `/limit admin add <rule> <amount>`
> >
> > ___
> >
> > **Permission**: `dirtcore.limit.admin.add`  
> > **Arguments**:
> >
> > * `<rule>` - the [rule](Limit-Manager.md#rules)
> > * `<amount>` - the amount of blocks (**min**: 1)
> >
> > Limits the amount of the block in hand to `amount` that can be placed in the context of `rule`.
> >
> > The following conditions must be met:
> >
> > * the command sender must have a block in hand
> > * the block in hand must not be [empty](General-Definitions.md#empty-block)
> > * the block in hand must not be [limited](Limit-Manager.md#limited-block)
> >
> > Example: `/limit admin add GLOBAL 1`

> # `/limit admin bypass [target]`
>
> ___
>
> **Permission**: `dirtcore.limit.admin.bypass`  
> **Arguments**:
>
> * `[target]` - the target player (**default**: command sender)
>
> Lets `target` bypass limits. If `target` is already bypassing limits, the `target` will stop
> bypassing limits instead.
>
> Example: `/limit admin bypass`, `/limit admin bypass AlphaConqueror`

> # `/limit admin edit <block> <reason|rule>`
>
> ---
>
> > # `/limit admin edit <block> reason remove`
> >
> > ___
> >
> > **Permission**: `dirtcore.limit.admin.edit.reason`  
> > **Arguments**:
> >
> > * `<block>` - the block
> >
> > Removes the [reason](Limit-Manager.md#reason) of
> > the [limited block](Limit-Manager.md#limited-block) for `block`.
> >
> > The following conditions must be met:
> >
> > * `block` must not be [empty](General-Definitions.md#empty-block)
> > * `block` must be [limited](Limit-Manager.md#limited-block)
> >
> > Example: `/limit admin edit minecraft:dirt reason remove`
>
> > # `/limit admin edit <block> reason set <reason>`
> >
> > ___
> >
> > **Permission**: `dirtcore.limit.admin.edit.reason`  
> > **Arguments**:
> >
> > * `<block>` - the block
> > * `<reason>` - the reason
> >
> > Sets `reason` as the [reason](Limit-Manager.md#reason) of
> > the [limited block](Limit-Manager.md#limited-block) for `block`.
> >
> > The following conditions must be met:
> >
> > * `block` must not be [empty](General-Definitions.md#empty-block)
> > * `block` must be [limited](Limit-Manager.md#limited-block)
> > * `reason` must not be blank
> >
> > Example: `/limit admin edit minecraft:dirt reason remove`
>
> > # `/limit admin edit <block> rule remove <rule>`
> >
> > ___
> >
> > **Permission**: `dirtcore.limit.admin.edit.rule`  
> > **Arguments**:
> >
> > * `<block>` - the block
> > * `<rule>` - the [rule](Limit-Manager.md#rules)
> >
> > Removes `rule` as a [rule](Limit-Manager.md#rules) from
> > the [limited block](Limit-Manager.md#limited-block) for `block`.
> >
> > The following conditions must be met:
> >
> > * `block` must not be [empty](General-Definitions.md#empty-block)
> > * `block` must be [limited](Limit-Manager.md#limited-block)
> > * `rule` must be included in the [limited block](Limit-Manager.md#limited-block)
> >
> > Example: `/limit admin edit minecraft:dirt rule remove GLOBAL`
>
> > # `/limit admin edit <block> rule set <rule> <amount>`
> >
> > ___
> >
> > **Permission**: `dirtcore.limit.admin.edit.rule`  
> > **Arguments**:
> >
> > * `<block>` - the block
> > * `<rule>` - the [rule](Limit-Manager.md#rules)
> > * `<amount>` - the amount of blocks (**min**: 1)
> >
> > Sets `rule` as a [rule](Limit-Manager.md#rules) with `amount` to
> > the [limited block](Limit-Manager.md#limited-block) for `block`.
> >
> > The following conditions must be met:
> >
> > * `block` must not be [empty](General-Definitions.md#empty-block)
> > * `block` must be [limited](Limit-Manager.md#limited-block)
> >
> > Example: `/limit admin edit minecraft:dirt rule set GLOBAL 1`

> # `/limit admin entry remove <blockPos> [world]`
>
> ___
>
> **Permission**: `dirtcore.limit.admin.entry`  
> **Arguments**:
>
> * `<blockPos>` - the [block position](General-Definitions.md#block-position) of the limited block
    entry
> * `[world]` - the world (**default**: command sender world)
>
> Removes all limited block entries at `blockPos` in `world`.
>
> Example: `/limit admin entry remove ~ ~ ~`, `/limit admin entry remove ~ ~ ~ minecraft:overworld`

> # `/limit admin remove [block]`
>
> ___
>
> **Permission**: `dirtcore.limit.admin.remove`  
> **Arguments**:
>
> * `[block]` - the block (**default**: command sender block in hand)
>
> Removes the [limited block](Limit-Manager.md#limited-block) for `block`.
>
> The following conditions must be met:
>
> * `block` must not be [empty](General-Definitions.md#empty-block)
> * `block` must be [limited](Limit-Manager.md#limited-block)
>
> Example: `/limit admin remove`, `/limit admin remove minecraft:dirt`

---

> # `/limit details [block]`
>
> ___
>
> **Permission**: `dirtcore.limit.details`  
> **Arguments**:
>
> * `[block]` - the block (**default**: command sender block in hand)
>
> Displays the graphical listing of details of the [limited block](Limit-Manager.md#limited-block)
> for `block`.
>
> The following conditions must be met:
>
> * `block` must not be [empty](General-Definitions.md#empty-block)
> * `block` must be [limited](Limit-Manager.md#limited-block)
>
> Example: `/limit details`, `/limit details minecraft:dirt`
>
> ![](img/limit_details.png)

> # `/limit entries [block]`
>
> ___
>
> **Permission**: `dirtcore.limit.entries.own`  
> **Arguments**:
>
> * `[block]` - the block (**default**: command sender block in hand)
>
> **Options**:
>
> * `--chunkPos` - the chunk position to use as a reference (**default**: command sender chunk
    position)
> * `--page` - the page (**default**: 1, **min**: 1)
> * `--target` - the user target (**default**: command sender,
    **permission**: `dirtcore.limit.entries.others`)
>
> Displays the graphical listing of details of the [limited block](Limit-Manager.md#limited-block)
> for `block`.
>
> The following conditions must be met:
>
> * `block` must not be [empty](General-Definitions.md#empty-block)
> * `block` must be [limited](Limit-Manager.md#limited-block)
>
> Example: `/limit entries`, `/limit entries minecraft:dirt`,
> `/limit entries --target AlphaConqueror`
>
> ![](img/limit_entries.png)
>
> The `[-]` button can be used to remove the related entry.

---

# `/limit list [page|target]`

![](img/limit_list.png)

**Format**: `identifier` `[rule count]...`  
**Example**: `minecraft:dirt` `[0/20]`

The `identifier` serves as a button to display the details of the related limited block.  
The `[rule count]` displays the amount of placed blocks compared to the maximum amount that can be
placed. Hovering over it displays the description of the related rule, clicking on it shows all
entries of the related limited block in the context of the related rule.

> # `/limit list [page]`
>
> ___
>
> **Permission**: `dirtcore.limit.list.own`  
> **Arguments**:
>
> * `[page]` - the page (**min**: 1)
>
> Lists all [limited blocks](Limit-Manager.md#limited-block).
>
> The following conditions must be met:
>
> * `block` must not be [empty](General-Definitions.md#empty-block)
> * `block` must be [limited](Limit-Manager.md#limited-block)
>
> Example: `/limit list`, `/limit list 1`

> # `/limit list <target> [page]`
>
> ___
>
> **Permission**: `dirtcore.limit.list.others`  
> **Arguments**:
>
> * `<target>` - the target user
> * `[page]` - the page (**min**: 1)
>
> Lists all [limited blocks](Limit-Manager.md#limited-block) using `target` as the context.
>
> Example: `/limit list AlphaConqueror`, `/limit list AlphaConqueror 1`

___

> # `/limits`
>
> ___
>
> **Redirects to**: [/limit list [page|target]](#limit-list-pagetarget)
>
> Example: `/limits`

---
