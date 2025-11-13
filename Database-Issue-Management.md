To prepare a new book for entering it into the Optolith database, issues have to be created first. One issue must be a super-issue for the whole book and then there must be several sub-issues for each contained entity. The issues must be created in the [elyukai/optolith-client](https://github.com/elyukai/optolith-client/issues) repository, since this is public and serves as a central hub for all feature-related issues.

## Overview

To prepare a book for database entry, first create a super-issue for a book by creating a blank issue with the full name of the book as a template and label it with *Domain: Static Data* and *Publication*, as well as *Locale: …* for the language the book is in. Assign yourself to the issue to make it clear to others that you are currently working on it. In the comment, name the printing and/or publication date of the book that you use for creating the issues. Specifying the ‘version’ of the book can help identifying inconsistencies when others enter the data for that book.

To create sub-issues for a book, create issues based on the *New Book Data* issue template. The title uses the abbreviation for the book (e.g. CR for Core Rules or AMA3 for Aventurische Magie III). Other instructions are contained in the issue template and are not shown when created—so you do not have to delete these comments. Labels are also automatically added.

### Boards

To make work more easily trackable, there are a couple of relevant boards for database work:

* [*Optolith Publications*](https://github.com/users/elyukai/projects/4) contains an overview of the state of all publications.
* [*Optolith Missing Entries by Category*](https://github.com/users/elyukai/projects/6) contains all the sub-issues and is used to look for new work to do.
* *Optolith x.y.z Planning* (multiple boards) contain issues that are planned for a specific major or minor release (e.g. *Optolith 1.6.x Planning* for Optolith 1.6 and patch releases, *Optolith 2.0.x Planning* for Optolith 2.0 and patch releases). You can find all these boards under [Projects](https://github.com/elyukai/optolith-client/projects?query=is%3Aopen+sort%3Atitle-asc+planning).

### Milestones and planning boards

There are also [milestones](https://github.com/elyukai/optolith-client/milestones) that make issue progress more directly visible. They represent single releases. They are related to the planning boards as well. For example, the *Optolith 2.0.x* board might include work for the 2.0.0 and 2.0.1 releases and thus the 2.0.0 and 2.0.1 milestones.

Add all super-issues to the *Publications* board and all sub-issues to the *Missing Entries* board, according to the rules of each project (see sections below).

**For work before Optolith V2:** Assign all both publication issues and sub-issues to the *Optolith 2.0.x Planning* board and the *Optolith 2.0.0* milestone.

**For work after the Optolith 2.0.0 release:** Assign publications and their sub-issues to the *next* planning board. So if the current release is 2.0.1, assign new issues to the 2.1.x board. Also assign them to the next minor release milestone, in this case it would be 2.1.0 (not 2.0.2). If there are bugs in the database that are also being tracked, they belong in the current planning board (in case of the current version being 2.0.1 it would be the 2.0.x board) and into the next patch release milestone (in this case 2.0.2).

## Detailed workflow

### Pre-checks

1. Check if there is an issue for the whole publication present. You can do so by searching for the publication name on the [`optolith-client` issues page](https://github.com/elyukai/optolith-client/issues). If not:
   1. Create a **New Issue** under on the [`optolith-client` issues page](https://github.com/elyukai/optolith-client/issues) as a blank issue (bottom option).
   2. Use the full publication title as the title of the issue.
   3. Add the labels *Domain: Static Data* and *Publication*. Also add the *Locale: …* label of the language the publication is written in.
   4. Confirm creation.
   5. Click on *Projects* in the sidebar on the right, select the *Publications* project, click out of the popover, and select the *Unprepared* status below the board name. Add the publication’s abbreviation and the publication’s release date as additional values for that board.
   6. Also add the issue to a fitting milestone and planning board (see the *Milestones and planning boards* section above).
2. Check if the publication is already assigned to someone who is working on the issues. If so, communicate to them how you can help and after that assign yourself to the issue as well. If the issue has no assignee, assign yourself.

### Actual workflow

1. Go through the whole publication (including the insides of the cover) and group each rule and crunch element that you find by their *entity*. *Entity* means the category of the element, for example, *Focus Rules* and *Advanced Combat Special Abilities* are entities. (For more information on entities, see the *Missing Entries per Category* section below.)
2. For each entity that is present in the book
   1. Create a **New Issue** under on the [`optolith-client` issues page](https://github.com/elyukai/optolith-client/issues) as a *New Book Data* issue.
   2. Use the publication’s abbreviation in combination with the pluralized entity name as the issue title, e.g. `MOA: Spells` for spells in *Magic of Aventuria*.
   3. The issue template already contains comments on how to write the issue exactly. As an overview: List each rule/crunch element that belongs to this entity by referencing the page and the name of the element as a list item.
   4. If you know that all entries are already in the database, you can note that down.
   5. If you are more experienced with the database, and you know that an entry cannot be entered into the database right now because of the schema not being flexible enough for this, or that an entry requires more logic work in Optolith itself, create separate issues and reference them in the last section of the issue.
   6. Add the *Locale: …* label of the language the publication is written in at the bottom section for metadata.
   7. Confirm creation.
   8. Click on *Projects* in the sidebar on the right, select the *Optolith Missing Entries by Category* project, click out of the popover, and select the status below the board name that matches the entity. See the *Missing Entries per Category* section below if there is no matching status.
   9. Also add the issue to a fitting milestone (by clicking on *Milestone*) and planning board (see the *Milestones and planning boards* section above).
   10. Click on *Relationships* and add the publication as a parent. Alternatively, add all issues as sub-issues in the publication issue later.
3. Finally, create another issue for the publication itself. Use the publication’s abbreviation in combination with the entity name as the issue title, e.g. `MOA: Publication` for *Magic of Aventuria*. Follow the rules under number 2 for this.
4. **Important:** Go into the *Optolith Missing Entries by Category* project board and put the issues you added in their correct chronological position. Effectively, each column in the board has to be sorted by the publication date of the publications they are part of. The issues should be sorted from old (top) to new (bottom).
    * You can check out the *Publications* board in the [*By Release Date*](https://github.com/users/elyukai/projects/4/views/2) tab, where you can see all publications in chronological order. This may help with sorting them correctly.

### Post-checks

If you are done creating issues for the book, remember to unassign yourself from the super-issue and move it into the **In Populating Database** column on the *Publications* board.

## A note on the versioning scheme

Optolith follows *semantic versioning*. That means that the three different parts of the version have a meaning. The first number is called the *major* version number, the second is called the *minor* version number and the third is called the *patch* version number. You increase the patch version number if there are bug fixes in a new version but no new features. You increase the minor version number if there are new features and possible bug fixes. The patch number is reset to zero then. If there are any breaking changes in a release, it is always an increase in the major version number and the two others are reset, no matter how big or small the breaking change is. You can typically ignore the major version bumps and just work with minor and patch releases unless told or managed otherwise by people working on the client or database schema.

Hopefully this clarifies a bit of the above section; why publications and their sub-issues typically belong to the next minor version board and milestone—they are new features, after all.

## Publications

Publications in each column in the Kanban board view must be sorted chronologically—from old to new.

When adding a publication to the board that has been released, or when you move a publication out of the unreleased column, add the release date to the respective issue in the Table view of the Publication board. This makes it easier to track the chronology of publications.

Each column has a distinct meaning:

* **Unreleased:** The book has not been released yet, but has been announced or is available in a preview version.
* **Unprepared:** The book has been released, but the sub-issues are not complete.
* **In Populating Database:** The book issue and its sub-issues are complete. The entries can be added or are already being added.
* **In Custom Logic Development:** The database entries are complete, but special logic has to be programmed or is currently in progress of being programmed in the client to make one or more entries work as expected.  For example, this might include a new type of prerequisite or special select options to be displayed.
* **Done:** Both database entries and custom logic (if applicable) are complete. In addition, make sure to remove the checkmark at *Is missing implementation* in the *Publication* entry in the database before moving an issue into this column. Moving an issue into this column should also close the issue.
* **Available in Stable:** Same as **Done**, except that the book is actually available for use in a stable release of Optolith.

## Missing Entries per Category

Sub-issues must be grouped by category/entity type and sorted chronologically from old to new. For the sorting, looking at the provided release dates in the *Publications* table view might help a lot.

To add a sub-issue to a column, there are two approaches:

* **In the project**
  1. Click on *Add item* in the respective column.
  2. Type `#` and select `optolith-client`.
  3. Then search for the issue by name or issue number or, if you want to add more, click on *Add items from elyukai/optolith-client* and select all the issues you want to add to the column.
* **In the issue you want to add**
  1. Click on *Projects* in the sidebar on the right.
  2. Select *Optolith Missing Entries by Category (DE)* and click out of the popover.
  3. Select the appropriate column for the sub-issue by clicking on *No status* next to *Status*.

If a column for a category/an entity is not available yet, create a new column for it. You can do that by going to the very right of the board view and click on the plus button at the top right of the right-most column.

Each column should map to a single entity in the database. You can see all available entities by checking out the home page of the database editor.

![TSONDB home page with a list of grouped entities](./tsondb-home.png)

## Closing issues

A sub-issue should be closed if the corresponding pull request has been merged. (More on pull requests in the [other guide](./Database-Editing-Workflow).) If all sub-issues related to populating the database have been closed, the publication issue can be moved into the **In Custom Logic Development** column. If all other issues have been fixed or if there were only sub-issues for populating the database, the publication issue itself can be closed once the *Is Missing Implementation* value for the publication and the language it was implemented in are *unchecked*.

In general, it is a good practice to close the issues automatically by referencing them in the merge commit for the respective pull request. (See the [other guide](./Database-Editing-Workflow) for more information as well.)
