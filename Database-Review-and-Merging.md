## Reviewing Pull Requests

Look out for the following things:

- All entries of the related issue have been updated (if already present) or added (if not yet present).
- No duplicate entries have been added.
- All entries have been formatted according to the `npm run format` script. If the TSONDB editor is used, this should happen automatically.
- All [editing specifics](./Database-Editing-Workflow#what-to-watch-out-for) have been followed.

## Merge Pull Requests

Merging a pull request should be done using the *squash merge* method. Commit messages for the development branches must follow [semantic commit messages](https://nitayneeman.com/posts/understanding-semantic-commit-messages-using-git-and-angular) to enable automatic change log generation.

### Summary

```txt
feat(content): add <entity name plural> from <publication name>
```

The `content` scope is used to denote changes in the database contents. Use no scope or a different scope if no or not solely content changes are part of a pull request.

#### Variables to replace

- `<entity name plural>`: the pluralized lowercase name of an entity, e.g. `advanced combat special abilities` for the `AdvancedCombatSpecialAbility` entity
- `<publication name>`: the original name of the publication

#### Examples

- `feat(content): add liturgical chants from AGÖ5`
- `fix(content): wrong IC of spell Odem Arcanum`

### Description

```txt
Refs: #<pr number>
Closes elyukai/optolith-client#<issue number>
Signed-off-by: <name> <<email>>
```

#### Variables to replace

- `<pr number>`: The number of this pull request.
- `<issue number>`: The issue this merge fixes.
- `<name>`: The name of the person merging the pull request. Either the GitHub name or the real name.
- `<email>`: The e-mail of the person merging the pull request. **Note that there has to remain a set of angle brackets around the e-mail address!**

#### Multiple issues

In the rare case of the pull request fixing multiple issues at once, provide multiple `Closes` footers on their own lines. Example:

```txt
Closes elyukai/optolith-client#1
Closes elyukai/optolith-client#2
Closes elyukai/optolith-client#3
```
