# Git Workflow

[[/images/workflow/workflow.png|example of the git workflow]]

## Types of branches
* MASTER branch (singleton)
  - Can only merge via a pull request from RELEASE or a HOTFIX branch
  - Pull requests should be done using 'squash and merge'
  - Can only be branched into DEVELOP or a HOTFIX branch
  - When a pull request is accepted from RELEASE or a HOTFIX branch, a tag must be created with the new version eg 1.0.1
    - In github go to Releases
    - Click 'Create a new release' or 'Draft a new release'
    - Define the tag (and add title and description if required)
  - When a pull request from a HOTFIX branch is accepted into MASTER, you must merge the HOTFIX branch into DEVELOP
  - Stage and Prod environments will use the build from MASTER
* DEVELOP branch (singleton)
  - Can be branched into a FEATURE branch
  - Integration environment will use the build from DEVELOP
  - When a release is ready, initiate a pull request into RELEASE
  - Before you start a pull request into RELEASE you must increment the version number
* FEATURE branches (scoped)
  - One branch per card - use the naming convention 'DS-[card number]' eg. 'DS-1758'
  - Remember to regularly merge DEVELOP into your branch as normal
  - When card is complete, merge branch into DEVELOP
  - DELETE YOUR BRANCH
    - `git push origin --delete [branch]`
* RELEASE branch (singleton)
  - 