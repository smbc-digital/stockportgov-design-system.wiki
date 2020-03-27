# Git Workflow

## Types of branches
* **MASTER branch** (singleton)
  - Can only merge via a pull request from RELEASE or a HOTFIX branch
  - Pull requests should be done using 'squash and merge'
  - Can only be branched into DEVELOP or a HOTFIX branch
  - When a pull request is accepted from RELEASE or a HOTFIX branch, a tag must be created with the new version eg 1.0.1
    - In github go to Releases
    - Click 'Create a new release' or 'Draft a new release'
    - Define the tag (and add title and description if required)
  - When a pull request from RELEASE or a HOTFIX branch is accepted into MASTER, you must merge the RELEASE or HOTFIX branch into DEVELOP
  - Stage and Prod environments will use the build from MASTER
* **DEVELOP branch** (singleton)
  - Can be branched into a FEATURE branch
  - Integration environment will use the build from DEVELOP
  - When a release is ready, initiate a pull request into RELEASE
  - Before you start a pull request into RELEASE you must increment the version number
  - Int environment will use the build from DEVELOP
* **FEATURE branches** (scoped)
  - One branch per card - use the naming convention 'DS-[card number]' eg. 'DS-1758'
  - Remember to regularly merge DEVELOP into your branch as normal
  - Remember to update the layout-templates if you override or create new classes
  - When a FEATURE is ready, initiate a pull request into RELEASE
  - When the pull request has been accepted, **DELETE YOUR BRANCH** using `git push origin --delete [branch]`
* **RELEASE branch** (singleton)
  - Can only merge via a pull request from DEVELOP or a RELEASE-FIX branch
  - When a release is ready to go into production, a pull request should be initiated into MASTER
  - QA environment will use the build from RELEASE
* **RELEASE-FIX branches** (scoped)
  - If fixes or changes are required on RELEASE, a RELEASE-FIX branch should be created off RELEASE using the naming convention 'RELFIX-[version]' eg. 'RELFIX-1.1.0'
  - When complete, initiate a pull request into RELEASE
  - You **DO NOT** need to increment the version number
  - When the pull request has been accepted, **DELETE YOUR BRANCH** using `git push origin --delete [branch]`
* **HOTFIX branches** (scoped)
  - Used for patch changes and hotfixes to production code
  - Only branched off MASTER using the naming convention 'FIX-[version]' eg. 'FIX-1.1.0'
  - When a HOTFIX is ready, initiate a pull request into MASTER
  - Before you start a pull request into MASTER you must increment the version number
  - When a HOTFIX is accepted into MASTER, master should also be merged into DEVELOP

## Example Git Workflow
[[/images/Workflow/Workflow.PNG|example of the git workflow]]
_Assume for this example that the current major release is v1.0.0_
1. New card 1967 is picked up by devs, it is a minor piece of work
2. FEATURE branch 'DS-1967' is created off DEVELOP
3. Work is done on the branch and desk-checked locally
4. A pull request is initiated from FEATURE branch 'DS-1967' into DEVELOP
5. The code is reviewed and the pull request accepted
6. FEATURE branch 'DS-1967' is deleted
7. The decision is taken to prepare to release this work
8. The version number of DEVELOP is incremented to v1.1.0
9. A pull request is initiated from DEVELOP into RELEASE
10. The code is reviewed and the pull request accepted
11. The work is QA'd
12. A fix is required before releasing
13. RELEASE-FIX branch 'RELFIX-1.1.0' is created off RELEASE
14. The fix is made and a pull request is initiated from 'RELFIX-1.1.0' into RELEASE
15. The pull request is accepted and 'RELFIX-1.1.0' branch is deleted
16. A pull request is initiated from RELEASE into MASTER
17. The pull request is accepted
18. RELEASE is merged into DEVELOP
19. A hotfix is required in production
20. HOTFIX branch 'FIX-1.1.0' is created off MASTER
21. The fix is made and the version is incremented to v1.1.1
22. A pull request is initiated from 'FIX-1.1.0' into MASTER
23. The pull request is accepted and 'FIX-1.1.0' branch is deleted
24. MASTER is merged into DEVELOP and a pull request initiated from MASTER into RELEASE 