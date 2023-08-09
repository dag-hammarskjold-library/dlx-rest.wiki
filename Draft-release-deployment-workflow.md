### Release workflow

> note: the roles of Maintainer and Dev can be one or more people.

1. Maintainer creates a milestone to collect issues targeted for the release.
2. Devs issue PRs to close each issue. 
3. Maintainer + devs do review/test process of each PR and merge each to master.
5. When all the issues in the milestone have been closed, maintainer creates a **QAT** release from the master branch using the established naming and description conventions. 
6. Maintainer deploys the app to **QAT** using the release tag.
7. Maintainer ensures any required admin tasks are run in the **QAT** database (may not apply if no admin tasks are necessary).
8. Maintainer notifies **QAT** users (UX Checkin participants) that the **QAT** deployment has been updated by sharing the link to the release.
9. **QAT** testing:
    1. Identify regressions: If there are problems identified as a result of the **QAT** release (regressions), note them as issues. If regressions:
        1. Return to step 1 creating a new milestone encompassing only the regression issues as an incremental release target.
10. Maintainer confirms **QAT** release has passed **QAT** testing.
11. Maintainer consults with **QAT** users to determine if **UAT** deployment is desired. If so:
    1. Maintainer creates a **UAT** release from the **QAT** release tag.
        1. Maintainer deploys the app to **UAT** using the release tag.
        2. Maintainer ensures any required admin tasks are run in the **UAT** database (may not apply if no admin tasks are necessary).
        3. Notify **QAT** users that the **UAT** deployment has been updated by sharing the link to the release. **QAT** users will inform **UAT** users of the **UAT** testing procedure.
    2. **UAT** testing:
        1. Identify regressions: If there are any problems identified as a result of the **QAT** release that were not detected in **QAT** testing, record them as issues. If regressions:
            * Return to step 1 creating a new milestone encompassing only the regression issues as an incremental release target.
12. Maintainer confirms **UAT** release has passed **UAT** testing.
13. Maintainer creates a **Production** release from the master branch.
14. Maintainer deploys the app to the **Production** environment using the release tag.
15. Maintainer ensures any required admin tasks are run in the **Production** database (may not apply if no admin tasks are necessary).
16. Notify all stakeholders the **Production** deployment has been updated.