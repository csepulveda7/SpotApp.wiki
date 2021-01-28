## Rules:
* Work on separate branches (Main & Development) to avoid unnecessary merge conflicts
* Make sure to **always** **pull** before working on your codebase
* Make sure to always `npm install` after pulling, to make sure the `package.json` is up-to-date and avoid any build errors
* Only commit/push **working code** onto the **development** branch
* Please have someone review your code by submitting a **pull request**, instead of just automatically merging to main.
* **DO NOT DELETE** the development branch
    * Even if Github says "everything is up-to-date, you can safely delete the branch now"
    * You may be potentially deleting other people’s work.


## Main branch
* A permanent branch which always reflects a production-ready state.
* Must maintain a working version of the app at all times
* Features are only pushed to this branch once they have been completed and tested.
## Development branch
* In-progress code/features will be written in the development branch.
* Used for connecting frontend & backend together and testing new features
* When a feature has been finished and fully tested, the developer will submit a pull request to merge their code onto the main branch
* 1-2 other devs will review this code to ensure it follows the code style guidelines, does not have any hidden ‘app-breaking’ code, and overall will work properly with the main codebase.
* Once the code is reviewed and any issues are fixed, the development branch code will be merged.

## Helpful Resources
* [Git Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* [Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
