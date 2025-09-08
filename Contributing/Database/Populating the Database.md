If you want to add entries from books to the database, take a look at the Missing Entries per Category board and identify categories with only unassigned issues. You can also participate in categories with issues to other contributors, but then you must communicate with them who is doing what not to end up with duplicate entries.

Assign yourself to the issue you’re working on—if there are multiple people working on the same issue, there are multiple assignees.

If you don’t have time to finish working on an issue, that’s totally fine, of course, just **please unassign yourself** then and **quickly describe what you did** so far and **where to find** your work. This makes it possible for others to continue where you left off.

### Installation for non-coders

To install the database on your computer for the first time, make sure to install required software first. You will need the following programs:

* [Git](https://git-scm.com/downloads)
* [Node.js](https://nodejs.org/en/download) at version 24 or higher (see a lower section for “prebuilt” installers)

Then follow the instructions in the [elyukai/optolith-data-installer](https://github.com/elyukai/optolith-data-installer) repository. It contains a script that allows the installation without using any terminal or code editor directly. During the installation, you’ll be prompted to enter your GitHub username and password for authentication. This is required to copy the private database repository to your hard drive.

### Installation for coders

If you are familiar with coding, you will probably have Git installed already, and you can also choose your preferred way to install Node.js. To actually get the database, clone the [elyukai/optolith-data](https://github.com/elyukai/optolith-data) repository and install the necessary dependencies using `npm install`/`npm i`.

### Running the database editor for non-coders

Like the installer script, there is a script for starting the database program. This is within the database repository and, again, according to your operating system either `run.sh` (macOS/Linux) or `run.ps1` (Windows). It makes sure that your version of the database is up-to-date and starts the database program afterwards. You can access the database editor in the browser of your choice under [http://localhost:3000](http://localhost:3000).

### Running the database editor for coders

There are multiple commands to choose from:

* `npm start`/`npm run start:win`: start the database server at [http://localhost:3000](http://localhost:3000)
* `npm test`/`npm run test:win`: validate the database files and emit all errors
* `npm run format`/`npm run format:win`: format the contents of the database files to provide consistent and predictable Git diffs
