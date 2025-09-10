If you want to add entries from books to the database, take a look at the *Missing Entries per Category* board and identify categories with **only unassigned issues**—i.e. nobody else is working on this column yet. You can also participate in categories with issues to other contributors, but then you must communicate with them who is doing what—otherwise you might be working on the same things.

Assign yourself to the issue you’re working on—if there are multiple people working on the same issue, there are multiple assignees.

If you do not have time to finish working on an issue, that is totally fine, of course, just **please unassign yourself** then and **quickly describe what you did** so far and **where to find** your work. This makes it possible for others to continue where you left off.

## Workflow Overview

After you picked an issue and assigned yourself to it, switch to the editor in your browser. The following steps give you an overview over how to approach each single issue. Please note that the workflow might be different if you are a translator adding a potentially completely new language to Optolith.

### New content (most likely for German)

#### Pre-checks for adding new content

Is there already a publication branch, i.e. a branch for the whole publication? If not:

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new publication branch following the branch name pattern outlined below.

#### Actual insertion workflow

1. Make sure that you are on the branch for the new publication.
2. Create a new branch for the sub-issue that follows the branch name conventions below.
3. For each entry in the publication that belongs to / is referenced by the issue, check if the entry is already part of the database? If yes, only add the publication as a new source. If no, create a new entry and fill in all details that can be entered.
4. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You can split up your work into multiple commits if you prefer. They are like safe points, so you can also commit unfinished work. You do not need to follow any naming convention for them, just make them usable for yourself. Push the changes to the repository on GitHub.
5. Once done, or you are stuck, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the publication branch as the *base* branch and your own branch as the *compare* branch. In the description, state what you did and if you are currently stuck or unsure, mention this as well.
6. Others will comment on your PR and help you fix any remaining issues. This keeps everything in a single place. Your PR automatically updates whenever you push new changes in the editor.
7. If everything is working, your PR will be approved and the changes will be merged into the publication branch.

#### Finalizing new content from a publication

1. Check that all sub-issue branches have been merged into the publication branch.
2. Create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the `develop` branch (**pre-V2: `develop-V2` branch**) as the *base* branch and the publication branch as the *compare* branch.
3. If everything is working, the PR will be approved and the changes will be merged into the development branch.

### For new translations only

#### Pre-checks for translations

Is there already a publication branch, i.e. a branch for the whole publication? If not:

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new publication branch following the branch name pattern outlined below.

#### Actual translation workflow

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new branch that follows the branch name conventions below.
3. Add the new language as a `Locale` if it is not already present. Ask others if you are unsure what identifier / language code to use for the new language.
4. Add the localized name of the publication to the publication if it has not been added already and make sure that *missing implementation* is checked.
5. For each entry in the publication that belongs to / is referenced by the issue:
   1. Search for the publication in the source section of the entry and add the page(s) for your language.
   2. Add necessary translations in all applicable translation sections of the entry.
6. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You can split up your work into multiple commits if you prefer. They are like safe points, so you can also commit unfinished work. You do not need to follow any naming convention for them, just make them usable for yourself. Push the changes to the repository on GitHub.
7. Once done, or you are stuck, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the publication branch as the *base* branch and your own branch as the *compare* branch. In the description, state what you did and if you are currently stuck or unsure, mention this as well.
8. Others will comment on your PR and help you fix any remaining issues. This keeps everything in a single place. Your PR automatically updates whenever you push new changes in the editor.
9. If everything is working, your PR will be approved and the changes will be merged into the publication branch.

#### Finalizing translations from a publication

1. Check that all sub-issue branches have been merged into the publication branch.
2. Create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the `develop` branch (**pre-V2: `develop-V2` branch**) as the *base* branch and the publication branch as the *compare* branch.
3. If everything is working, the PR will be approved and the changes will be merged into the development branch.

### Text formatting

When copying texts from PDF files or the *RegelWiki*, make sure to remove all newlines that do not denote a paragraph (in the PDF layouts, new paragraphs are made visible by indentation or the previous line not filling the whole column space). Separate paragraphs with two newlines. If there is any other formatting such as italic or bold text, format the text using [Markdown](https://www.markdownguide.org/getting-started/). For text areas that support Markdown, the editor provides a preview on the right side, so that you can verify that your markup is correct.

#### Spell names

Surround the spell's name with an HTML tag and write the name in &lsquo;sentence case&rsquo; instead of &lsquo;uppercase&rsquo;.

Example: FLIM FLAM will be

```md
<span class="name--spell">Flim Flam</span>
```

#### Liturgical Chant names

Surround the chant's name with an HTML tag and write the name in &lsquo;sentence case&rsquo; instead of &lsquo;small caps&rsquo;.

Example: <span style="font-variant: small-caps;">Banish Light</span> will be

```md
<span class="name--chant">Banish Light</span>
```

### What to watch out for

- Entries might span multiple pages. In those cases, use *First Page* **as well as** *Last Page*.
- Entries might require work across multiple entities. For example, a special ability might add a new skill application. Make sure you covered everything for each entry.
- Provide markup for all texts. (See previous section)

### Branch name conventions

The name for a new branch implementing a complete publication must follow the pattern `feature/<locale code>/<pub abbr>`; branches implementing a single sub-issue must follow the pattern `feature/<locale code>/<pub abbr>/<entity plural>`.

- `<locale code>` is the locale code of the language the content is added in (e.g. `de-DE` for German),
- `<pub abbr>` needs to be replaced with the lowercase abbreviation of the publication (e.g. `ama3` for *Aventurische Magie III*) and
- `<entity plural>` needs to be replaced with the lowercase and pluralized entity name that is being worked on (e.g. `general-special-abilities` for *General Special Abilities*/*Allgemeine Sonderfertigkeiten*). Note that spaces must be replaced with hyphens.
