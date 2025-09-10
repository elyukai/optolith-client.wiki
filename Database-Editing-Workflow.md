If you want to add entries from books to the database, take a look at the *Missing Entries per Category* board and identify categories with **only unassigned issues**—i.e. nobody else is working on this column yet. You can also participate in categories with issues to other contributors, but then you must communicate with them who is doing what—otherwise you might be working on the same things.

Assign yourself to the issue you’re working on—if there are multiple people working on the same issue, there are multiple assignees.

If you do not have time to finish working on an issue, that is totally fine, of course, just **please unassign yourself** then and **quickly describe what you did** so far and **where to find** your work. This makes it possible for others to continue where you left off.

## Workflow Overview

After you picked an issue and assigned yourself to it, switch to the editor in your browser. The following steps give you an overview over how to approach each single issue:

1. Make sure that you are on the `develop` branch (**pre-V2: `develop-V2` branch**).
2. Create a new branch that follows the branch name conventions below.
3. For each entry in the publication that belongs to / is referenced by the issue, check if the entry is already part of the database? If yes, only add the publication as a new source. If no, create a new entry and fill in all details that can be entered.
4. Stage all your changes using the Git pane on the right. Describe in the commit message text field, what you did. You can split up your work into multiple commits if you prefer. They are like safe points, so you can also commit unfinished work. You do not need to follow any naming convention for them, just make them usable for yourself. Push the changes to the repository on GitHub.
5. Once done, or you are stuck, create a pull request (PR) [in the `optolith-data` repository](https://github.com/elyukai/optolith-data/pulls) with the `develop` branch (**pre-V2: `develop-V2` branch**) as the base and your own branch as the compare branch. In the description, state what you did and if you are currently stuck or unsure, mention this as well.
6. Others will comment on your PR and help you fix any remaining issues. This keeps everything in a single place. Your PR automatically updates whenever you push new changes in the editor.
7. If everything is working, your PR will be approved and the changes will be merged into the development branch.

When copying texts from PDF files or the *RegelWiki*, make sure to remove all newlines that do not denote a paragraph (in the PDF layouts, new paragraphs are made visible by indentation or the previous line not filling the whole column space). Separate paragraphs with two newlines. If there is any other formatting such as italic or bold text, format the text using [Markdown](https://www.markdownguide.org/getting-started/). For text areas that support Markdown, the editor provides a preview on the right side, so that you can verify that your markup is correct.

### Branch name conventions

The name for a new branch must follow the pattern `feature/<locale code>/<pub abbr>/<entity plural>`, where

- `<locale code>` is the locale code of the language the content is added in (e.g. `de-DE` for German),
- `<pub abbr>` needs to be replaced with the lowercase abbreviation of the publication (e.g. `ama3` for *Aventurische Magie III*) and
- `<entity plural>` needs to be replaced with the lowercase and pluralized entity name that is being worked on (e.g. `general-special-abilities` for *General Special Abilities*/*Allgemeine Sonderfertigkeiten*). Note that spaces must be replaced with hyphens.
