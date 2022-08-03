# Eclipse Che development life cycle

Eclipse Che follows a 3-week sprint cycle, with a new minor release after every sprint. We also do a patch releases after the first and second week of every sprint. During the last week of the current sprint, we review and prioritize the backlog to plan the following sprint.

We break the major functionality into epics that have sub-issues which may span many sprints / releases. We do our best to incorporate fully complete features in a single release, but feature complexity often requires that we break functionality across multiple releases (milestones).

The epics and features that roll into a milestone are determined by pull request readiness of the feature at the time a milestone begins. In other words, we only place into a milestone features that are code complete and waiting for master-integration and testing.

Full details of all of the work in a specific release is included in the [release changelog](https://github.com/eclipse/che/releases/latest).

# Current sprint planning

At any time you can see what is being worked on:
- See [high level planning per sprint per team](https://github.com/eclipse/che/labels/kind%2Fplanning)
- See [issues in the current sprint](https://github.com/eclipse/che/labels/sprint%2Fcurrent).
- See [issues planned for the following sprint](https://github.com/eclipse/che/labels/sprint%2Fnext).
- See epics with ETA [3 months](https://github.com/eclipse/che/labels/roadmap%2F3-months), [6 months](https://github.com/eclipse/che/labels/roadmap%2F6-months) and [12 months](https://github.com/eclipse/che/labels/roadmap%2F1-year)

# Our plans for the next 3 months

`Updated: August 2022`

### Theme: Simple

|         |Feature                                   | ETA      | Owner    |
|:-------:|------------------------------------------|----------|----------|
|:ok_hand:|[Git zero config (always use OAuth flow, git push should work out of the box)](https://github.com/eclipse/che/issues/20583)  | 2022 Q3 | @RedHat |
|:ok_hand:|[Production-ready support for VS Code editor](https://github.com/eclipse/che/issues/20500) | 2022 Q3 | @RedHat |
|:ok_hand:|[Support inner loop Kubernetes and OpenShift components](https://github.com/eclipse/che/issues/17894) | 2022 Q3 | @RedHat |
|:ok_hand:|[Decommissioning PostgreSQL database](https://github.com/eclipse/che/issues/21374) | 2022 Q4 | @RedHat |
|:ok_hand:|[Improve Devfile editing UX](https://github.com/eclipse/che/issues/21606) | 2022 Q4 | @RedHat |

### Theme: Fast

|         |Feature                                   | ETA      | Owner    |
|:-------:|------------------------------------------|----------|----------|
|:runner: |[Che browser extension](https://github.com/eclipse/che/issues/11584) | 2022 Q4 | @RedHat |
|:runner: |[Warn users when they are trying to run a workspace that is likely to fail](https://github.com/eclipse/che/issues/20509) | 2022 Q4 | @RedHat |
|:runner: |[Support of multiple running workspaces in async mode](https://github.com/eclipse/che/issues/21156) | 2022 Q4 | @RedHat |


### Theme: Cloud Native

|         |Feature                                   | ETA      | Owner    |
|:-------:|------------------------------------------|----------|----------|
|:cloud: |[When a devfile is not present Che should include a UDI based dev container in the workspace](https://github.com/eclipse/che/issues/21340) | 2022 Q3 | @RedHat |
|:cloud: |[Support containerContribution component type in DevWorkspace](https://github.com/devfile/devworkspace-operator/issues/656)| 2022 Q3 | @RedHat |
|:cloud: |[Allow admins to change workspace inactivity and run timeout](https://github.com/eclipse/che/issues/21390)| 2022 Q3 | @RedHat |
|:cloud: | [Handle gracefully Devfiles with a version not supported by Che](https://github.com/eclipse/che/issues/20738) | 2022 Q4 | @RedHat |



# Past Releases

A new Che stable version is released every 3 weeks. The full list as well as the details of every single releases is available [on the GitHub release page](https://github.com/eclipse/che/releases/latest).