If you want to add entries from books to the database, take a look at the [_Missing Entries per Category_](https://github.com/users/elyukai/projects/6/views/1) board and identify categories with **only unassigned issues**—i.e. nobody else is working on this column yet. You can also participate in categories with issues to other contributors, but then you must communicate with them who is doing what—otherwise you might be working on the same things.

Assign yourself to the issue you’re working on—if there are multiple people working on the same issue, there are multiple assignees.

If you do not have time to finish working on an issue, that is totally fine, of course, just **please unassign yourself** then and **quickly describe what you did** so far and **where to find** your work. This makes it possible for others to continue where you left off.

In general, it makes sense to look out for the following criteria when selecting an issue to work on.

- The easiest option to not collide with anything else is to pick an entity that nobody else is working on. You can detect that by looking at the respective column in the _Missing Entries per Category_ board. If the first issue is unassigned (no avatar in the top right corner), or the first unassigned issue is the first that is still open (closed issues have a purple circle with a checkmark or a gray circle with a diagonal line), then nobody else is working on the entity right now. Start with the first issue and then move further down the list following the workflow rules below.
- If you want to work on a specific entity and the entity is already being worked on (i.e. the previous bullet point does not apply), check which entries are being added by assigned issues. If there are new entries in assigned issues that you depend on, do not assign yourself and do not enter new content, unless you know how to work around this in the underlying file system.
  - Should there be any issues that are not directly identifiable as a normal issue for adding more content (such as about migrations or missing schema or anything like that), do not assign yourself and do not enter new content.

## Workflow Overview

After you picked an issue and assigned yourself to it, switch to the editor in your browser. The following steps give you an overview over how to approach each single issue. Please note that the workflow might be different if you are a translator adding a potentially completely new language to Optolith.

### New content (most likely for German)

#### Pre-checks

1. Check if the issue for the publication itself has already been addressed. If not:
   1. Has the issue been assigned to someone? If yes, wait for the issue to be closed or work on a publication with a closed publication issue. If no:
   2. Assign the issue to yourself.
   3. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
   4. Create a new branch for the sub-issue that follows the branch name conventions below (the one for the publication entry).
   5. Add or update the publication entry under _Publications_ in the editor.
   6. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You do not need to follow any naming convention for it. Push the changes to the repository on GitHub.
   7. Once done, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the development branch as the _base_ branch and your own branch as the _compare_ branch. In the description, link the corresponding issue using the phrase `Closes elyukai/optolith-client#<X>` on a single line, where `<X>` needs to be replaced with the issue number.
2. Wait for the PR to be approved and merged before continuing. Publication PRs should be approved and merged within 24 hours.

#### Actual workflow

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new branch for the sub-issue that follows the branch name conventions below.
3. For each entry in the publication that belongs to / is referenced by the issue, check if the entry is already part of the database? If yes, only add the publication as a new source. If no, create a new entry and fill in all details that can be entered.
4. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You can split up your work into multiple commits if you prefer. They are like safe points, so you can also commit unfinished work. You do not need to follow any naming convention for them, just make them usable for yourself. Push the changes to the repository on GitHub.
5. Once done, or you are stuck, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the development branch as the _base_ branch and your own branch as the _compare_ branch. In the description, state what you did and if you are currently stuck or unsure, mention this as well. Also link the corresponding issue using the phrase `Closes elyukai/optolith-client#<X>` on a single line, where `<X>` needs to be replaced with the issue number.
6. Others will comment on your PR and help you fix any remaining issues. This keeps everything in a single place. Your PR automatically updates whenever you push new changes in the editor.
7. If everything is working, your PR will be approved and the changes will be merged into the development branch.

### For new translations only

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new branch that follows the branch name conventions below.
3. Add the new language as a `Locale` if it is not already present. Ask others if you are unsure what identifier / language code to use for the new language.
4. Add the localized name of the publication to the publication if it has not been added already and make sure that _missing implementation_ is checked.
5. For each entry in the publication that belongs to / is referenced by the issue:
   1. Search for the publication in the source section of the entry and add the page(s) for your language.
   2. Add necessary translations in all applicable translation sections of the entry.
6. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You can split up your work into multiple commits if you prefer. They are like safe points, so you can also commit unfinished work. You do not need to follow any naming convention for them, just make them usable for yourself. Push the changes to the repository on GitHub.
7. Once done, or you are stuck, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the development branch as the _base_ branch and your own branch as the _compare_ branch. In the description, state what you did and if you are currently stuck or unsure, mention this as well.
8. Others will comment on your PR and help you fix any remaining issues. This keeps everything in a single place. Your PR automatically updates whenever you push new changes in the editor.
9. If everything is working, your PR will be approved and the changes will be merged into the development branch.

## Order of insertion and entry dependencies

Some entries depend on the existence of other entries. Professions reference special abilities and spells, special abilities reference spells and other special abilities. In order to create isolated pull requests the best way possible, there is a recommended order which entities of a book to enter first.

1. Focus and optional rules
2. Skills, spellworks, liturgical chants/ceremonies, magical actions
3. Advantages, disadvantages and special abilities
4. Professions
5. Cultures
6. Races

Sometimes, maintaining this order does not prevent you from running into issues when entries from an entity reference entries from a different entity and vice versa. In that case, you can include multiple entities **from the same publication** in a single branch and thus pull request. Make sure to include `Closes elyukai/optolith-client#…` statements for each of the issues the pull request closes on separate lines in the pull request description.

If you include multiple issues in the branch, the branch name can be derived from one of the entities, or you can find a name consisting of lowercase letters and hyphens that fit the new data, e.g. `feature/de-DE/ama3/special-abilities` for all special abilities from _Aventurische Magie III_.

## Text formatting

When copying texts from PDF files or the _RegelWiki_, make sure to remove all newlines that do not denote a paragraph (in the PDF layouts, new paragraphs are made visible by indentation or the previous line not filling the whole column space). Separate paragraphs with two newlines. If there is any other formatting such as italic or bold text, format the text using [Markdown](https://www.markdownguide.org/getting-started/). For text areas that support Markdown, the editor provides a preview on the right side, so that you can verify that your markup is correct.

### Headings

If you are editing longer texts that contain headings, such as focus rules, **use H1 headings** as the first level of headings. This is contrary to the normal understanding of headings, where only one H1 heading is supposed to be used as the heading for the whole and the rest is nested underneath.

Consider the title to be “H0” and then continue from this.

### Instance names and references

If an instance is referenced in the text, marking it with a special syntax will provide it with both proper styling (e.g. uppercase for spells and rituals) and the possibility to enhance the text with links.

Keep the name in normal case (e.g. only the first letter uppercase for spells and rituals) and provide the name of the entity as an attribute.

```md
^[Flim Flam](entity: "Spell")
```

Will result in: <span style="text-transform: uppercase;">Flim Flam</span>

To go even further and make it possible to enhance the text element further, provide the identifier of the instance as well.

```md
^[Flim Flam](entity: "Spell", instance: "0d072e3b-a44e-4a9f-a1a9-9c3208a336b9")
```

Format the spell or ritual as an attributed string and write the name in &lsquo;sentence case&rsquo; instead of &lsquo;uppercase&rsquo;, then add `"Spell"` or `"Ritual"` as the value for the `entity` attribute.

#### Example: Liturgical chant and ceremony names

```md
^[Banish Light](entity: "LiturgicalChant")
```

Will result in: <span style="font-variant: small-caps;">Banish Light</span>

### Table captions, subsections and cells spanning multiple columns

Captions and subsections are not a part of usual Markdown implementations, so these are added just here.

#### Table captions

```md
|# Caption #|
| Header 1 | Header 2 |
| -------- | -------- |
...
```

Add a line above the header row and put the caption between `|#` and `#|` tags.

#### Table sections

```md
...
| Cell 1 | Cell 2 |
| -------- | -------- |
| Cell 3 | Cell 4 |
...
```

Separate different sections of a table with a row with only dashes.

If you want the next line after the separator row to be section headers, use equal signs instead of dashes.

```md
...
| Cell 1 | Cell 2 |
| =========== | =========== |
| Subheader 1 | Subheader 2 |
| Cell 3 | Cell 4 |
...
```

#### Cells spanning multiple columns (`colspan`)

To make a cell extend through multiple columns, use an amount of pipe characters (`|`) at the end of the cell that equals the amount of cells to span. Not that to use this feature for a cell at the very right of the table, outer pipes must be provided.

The pipe characters must not have any whitespace between them.

```md
...
| Cell 1 | Cell 2 |
| Cell spanning two columns ||
| Cell 3 | Cell 4 |
...
```

### Containers

Sometimes, content in publications is put in boxes that look like paper, paper with metal borders at the bottom and top edges, or a darker semitransparent layer with metal bars and a mask.

To mimic these in content, use _containers_.

```md
::: paper

A paragraph

- List 1
- List 2

:::
```

Containers start and end with three colons and after the opening colons, the name/style of the container is specified. Currently, there are three styles available:

- `paper`
- `paper-bordered`
- `mask`

### Definition lists

Definition lists are a feature found in multiple Markdown implementation as an extended Markdown feature. For Optolith, this is used to document labelled descriptions. While not used directly but generated by Optolith, you can see the style of list in skill or spell definitions. There are multiple bold labels with texts afterwards.

Example:

**Check:** COU/COU/INT\
**Effect:** This spell heals QL×2 LP.\
**Casting Time:** 8 CR

In the database, you can accomplish the same using the following syntax:

```md
Check
: COU/COU/INT

Effect
: This spell heals QL×2 LP.

Casting Time
: 8 CR
```

You can use multi-line texts and even nested lists and also definition lists as content, just make sure to indent each subsequent line by 2 spaces. Example:

```md
Effect
: This spell heals QL×2 LP.

It causes 1 level of _Confusion_ for 4 combat rounds.
```

This would create two paragraphs under the `Effect` label.

### Icons

To render a mask icon, e.g. when referencing a page that contains information only dedicated to the GM, use `^[game master information](type: "gm-only")` in English, `^[Meisterinformationen](type: "gm-only")` in German or translate the text in square brackets to what it would translate to in the language you are using.

## Expressions

Throughout the editor, you will find so-called “expressions”. They are effectively mathematical expressions you can build yourself.

Take `(QLx2)+1` for example, which could be a calculation for the strength of a spell shield you would find in an official publication. The parentheses are technically not needed, as the multiplication operation precedes the addition anyway. So you have the multiplication of a variable `QL` with the constant value `2`. Then, the constant value `1` is added to the result.

If you think of multiplication and addition as mathematical functions `mul(x, y) = x * y` and `add(x, y) = x + y` (think `f(x) = x * 2` but with two parameters instead of only one), you could rewrite the original expression as `add(mul(QL, 2), 1)`. Even exponentiation like `x²` can be expressed as a function `pow(x, 2)` (for _power of 2_). But what can be observed is that both operands of a function can either be a simple value like a variable or a constant number, or the result of another function. And this is how expressions in the database editor work as well.

The ‘root’ of the expression as well as any ‘branch’ can be either an operation or a simple value, which could be seen equal to a ‘leaf’ if you consider the whole expression a ‘tree’:

```
                   QL
                  /
                 x
                / \
shield value = +   2
                \
                 1
```

This is why in the editor you have to choose between a _Value_ and different operations (_Addition_, _Multiplication_, and so on). A _Value_ can be a constant number like `1` or a specific variable like `QL`. These will depend on the context of the expression; you will find different options for values in different areas of the editor, although a _Constant_ value (a number) is very common in all of them.

You build up an expression from the root up to the leaves, so in the original `(QLx2)+1` you first select the _Addition_. Then you choose _Multiplication_ for the first and _Value_ for the second component. For the value, a value of type _Constant_ can be chosen and `1` being entered into the input field. For the multiplication, choose _Value_ for both components. Then choose _Quality Level_ (or something similar) for the first component and _Constant_ with a value of `2` for the second component.

If you imagine _Circle of Damnation_ being the _Quality Level_ option, the following screenshot from a real form from the editor would represent the expression `(QLx2)+1`:

![Nested form representing an expression](./tsondb-expression-example.png)

## What to watch out for

- Entries might span multiple pages. In those cases, use _First Page_ **as well as** _Last Page_.
- Entries might require work across multiple entities. For example, a special ability might add a new skill application. Make sure you covered everything for each entry.
- Provide markup for all texts. (See previous section)
  - Names of instances, especially names of spells, rituals, liturgical chants and ceremonies, must be formatted using attributed strings. The `entity` attribute is required, the `instance` attribute would be nice (because then it can be used to create a link in the application) but is not required.
- Use the correct typographic glyphs.
  - ` + `, ` − `, ` ×`, ` / ` for mathematical operators (notice the small spaces around them)
    - If the minus sign is used to denote a negative number, use a normal space before (if it is not at the start of the text) and no space after the minus sign.
  - `–` (en dash) for value ranges and when indicating a pause in a text (German: ›Gedankenstrich‹)
- Check all available fields in the editor and see if the provided values make sense in the context of the entry you are adding/editing. This includes object property values that are not added (they have an “Add …” button on the right if it makes sense to have it present).
- Entries that are part of focus rules or optional rules should have the respective focus or optional rule as a dependency so that the entry only shows up if the focus or optional rule is activated for the character.
- If you copy text from PDFs, make sure to only include line breaks that denote a paragraph or separate different formats (e.g. a simple paragraph and a list). Delete line breaks within paragraphs.
- Consider [special implementations](./Database-Specifics) for some entries if you are working with them or something similar to make decisions about how to implement new content.

## Branch name conventions

The name for a new branch implementing a sub-issue must follow the pattern `feature/<locale code>/<pub abbr>/<entity plural>`, e.g. `feature/de-DE/moa/spells` for spells in the English publication _Magic of Aventuria_. For entering or updating **the publication entry itself**, use the pattern `feature/<locale code>/<pub abbr>/<entity singular>`.

- `<locale code>` is the locale code of the language the content is added in (e.g. `de-DE` for German),
- `<pub abbr>` needs to be replaced with the lowercase abbreviation of the publication (e.g. `ama3` for _Aventurische Magie III_) and
- `<entity plural>` needs to be replaced with the lowercase and pluralized entity name that is being worked on (e.g. `general-special-abilities` for _General Special Abilities_/_Allgemeine Sonderfertigkeiten_). Note that spaces must be replaced with hyphens.
- `<entity singular>` needs to be replaced with the lowercase entity name that is being worked on (e.g. `general-special-ability` for _General Special Abilities_/_Allgemeine Sonderfertigkeiten_). Note that spaces must be replaced with hyphens.

## Updating your branch with changes from the `develop` branch

If you want to include recent changes from the `develop` branch (because you need certain new entries or because you want to update the editor or schema), follow these steps:

1. Make sure you do not have any uncommitted changes locally and that you have pushed all commits, so that you are totally in sync with the online version of your branch.
2. In the Pull Request for your branch, click the “Update branch” at the bottom of the page.
3. In your editor, pull the new commits.
4. Restart your editor (close the terminal and re-run the script).
