If you want to add entries from books to the database, take a look at the *Missing Entries per Category* board and identify categories with **only unassigned issues**—i.e. nobody else is working on this column yet. You can also participate in categories with issues to other contributors, but then you must communicate with them who is doing what—otherwise you might be working on the same things.

Assign yourself to the issue you’re working on—if there are multiple people working on the same issue, there are multiple assignees.

If you do not have time to finish working on an issue, that is totally fine, of course, just **please unassign yourself** then and **quickly describe what you did** so far and **where to find** your work. This makes it possible for others to continue where you left off.

## Workflow Overview

After you picked an issue and assigned yourself to it, switch to the editor in your browser. The following steps give you an overview over how to approach each single issue. Please note that the workflow might be different if you are a translator adding a potentially completely new language to Optolith.

### New content (most likely for German)

#### Pre-checks

1. Check if the issue for the publication itself has already been addressed. If not:
   1. Has the issue been assigned to someone? If yes, wait for the issue to be closed or work on a publication with a closed publication issue. If no:
   2. Assign the issue to yourself.
   3. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
   4. Create a new branch for the sub-issue that follows the branch name conventions below (the one for the publication entry).
   5. Add or update the publication entry under *Publications* in the editor.
   6. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You do not need to follow any naming convention for it. Push the changes to the repository on GitHub.
   7. Once done, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the development branch as the *base* branch and your own branch as the *compare* branch. In the description, link the corresponding issue using the phrase `Closes elyukai/optolith-client#<X>` on a single line, where `<X>` needs to be replaced with the issue number.
2. Wait for the PR to be approved and merged before continuing. Publication PRs should be approved and merged within 24 hours.

#### Actual workflow

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new branch for the sub-issue that follows the branch name conventions below.
3. For each entry in the publication that belongs to / is referenced by the issue, check if the entry is already part of the database? If yes, only add the publication as a new source. If no, create a new entry and fill in all details that can be entered.
4. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You can split up your work into multiple commits if you prefer. They are like safe points, so you can also commit unfinished work. You do not need to follow any naming convention for them, just make them usable for yourself. Push the changes to the repository on GitHub.
5. Once done, or you are stuck, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the development branch as the *base* branch and your own branch as the *compare* branch. In the description, state what you did and if you are currently stuck or unsure, mention this as well. Also link the corresponding issue using the phrase `Closes elyukai/optolith-client#<X>` on a single line, where `<X>` needs to be replaced with the issue number.
6. Others will comment on your PR and help you fix any remaining issues. This keeps everything in a single place. Your PR automatically updates whenever you push new changes in the editor.
7. If everything is working, your PR will be approved and the changes will be merged into the development branch.

### For new translations only

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new branch that follows the branch name conventions below.
3. Add the new language as a `Locale` if it is not already present. Ask others if you are unsure what identifier / language code to use for the new language.
4. Add the localized name of the publication to the publication if it has not been added already and make sure that *missing implementation* is checked.
5. For each entry in the publication that belongs to / is referenced by the issue:
   1. Search for the publication in the source section of the entry and add the page(s) for your language.
   2. Add necessary translations in all applicable translation sections of the entry.
6. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You can split up your work into multiple commits if you prefer. They are like safe points, so you can also commit unfinished work. You do not need to follow any naming convention for them, just make them usable for yourself. Push the changes to the repository on GitHub.
7. Once done, or you are stuck, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the development branch as the *base* branch and your own branch as the *compare* branch. In the description, state what you did and if you are currently stuck or unsure, mention this as well.
8. Others will comment on your PR and help you fix any remaining issues. This keeps everything in a single place. Your PR automatically updates whenever you push new changes in the editor.
9. If everything is working, your PR will be approved and the changes will be merged into the development branch.

### Text formatting

When copying texts from PDF files or the *RegelWiki*, make sure to remove all newlines that do not denote a paragraph (in the PDF layouts, new paragraphs are made visible by indentation or the previous line not filling the whole column space). Separate paragraphs with two newlines. If there is any other formatting such as italic or bold text, format the text using [Markdown](https://www.markdownguide.org/getting-started/). For text areas that support Markdown, the editor provides a preview on the right side, so that you can verify that your markup is correct.

#### Headings

If you are editing longer texts that contain headings, such as focus rules, **use H1 headings** as the first level of headings. This is contrary to the normal understanding of headings, where only one H1 heading is supposed to be used as the heading for the whole and the rest is nested underneath.

Consider the title to be “H0” and then continue from this.

#### Spell and ritual names

Format the spell or ritual as an attributed string and write the name in &lsquo;sentence case&rsquo; instead of &lsquo;uppercase&rsquo;, then add `"Spell"` or `"Ritual"` as the value for the `entity` attribute.

Example: <span style="text-transform: uppercase;">Flim Flam</span> will be

```md
^[Flim Flam](entity: "Spell")
```

#### Liturgical chant and ceremony names

Format the liturgical chant or ceremony as an attributed string and write the name in &lsquo;sentence case&rsquo; instead of &lsquo;small caps&rsquo;, then add `"LiturgicalChant"` or `"Ceremony"` as the value for the `entity` attribute.

Example: <span style="font-variant: small-caps;">Banish Light</span> will be

```md
^[Banish Light](entity: "LiturgicalChant")
```

### What to watch out for

- Entries might span multiple pages. In those cases, use *First Page* **as well as** *Last Page*.
- Entries might require work across multiple entities. For example, a special ability might add a new skill application. Make sure you covered everything for each entry.
- Provide markup for all texts. (See previous section)

### Branch name conventions

The name for a new branch implementing a sub-issue must follow the pattern `feature/<locale code>/<pub abbr>/<entity plural>`, e.g. `feature/de-DE/moa/spells` for spells in the English publication *Magic of Aventuria*. For entering or updating **the publication entry itself**, use the pattern `feature/<locale code>/<pub abbr>`.

- `<locale code>` is the locale code of the language the content is added in (e.g. `de-DE` for German),
- `<pub abbr>` needs to be replaced with the lowercase abbreviation of the publication (e.g. `ama3` for *Aventurische Magie III*) and
- `<entity plural>` needs to be replaced with the lowercase and pluralized entity name that is being worked on (e.g. `general-special-abilities` for *General Special Abilities*/*Allgemeine Sonderfertigkeiten*). Note that spaces must be replaced with hyphens.
