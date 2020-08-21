The script automatically modifies the `browser/omni.ja` file and creates a `.purgecaches` file.

Every time after `browser/omni.ja` is either **updated** (by Firefox or a package manager), **modified** by the script, or **restored** from backup, Firefox needs to be started, in order for these changes to be _applied_.
The script should only run after an **update** or a **restoration** has been _applied_.
It shouldn’t be run again after a **modification** has been applied.

During this startup the `.purgecaches` file must be in place; the startup automatically removes the file which ensures that the new `browser/omni.ja` is used.

If the script displays the error _“Error: You need to start and close Firefox again to apply the changes before running this script.”_, then the `.purgecaches` file still exists, meaning that Firefox hasn’t been started yet and hadn’t had a chance to _apply_ any **update**, backup **restoration**, or **modification**.