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
- See [PRs in code-review](https://github.com/eclipse/che/pulls?q=is%3Apr+is%3Aopen+label%3Astatus%2Fcode-review).
- See epics with ETA [3 months](https://github.com/eclipse/che/labels/roadmap%2F3-months), [6 months](https://github.com/eclipse/che/labels/roadmap%2F6-months) and [12 months](https://github.com/eclipse/che/labels/roadmap%2F1-year)

# Our plans for the next 3 months

`Updated: October 2021`

### Theme: Simple

|         |Feature                                   | ETA      | Owner    |
|:-------:|------------------------------------------|----------|----------|
|:ok_hand:|[Git zero config (always use OAuth flow to auth with Git providers, git push should work out of the box)](https://github.com/eclipse/che/issues/20583)  | 2022 Q1  | @RedHat |
|:ok_hand:|[Operator should be the only installation mechanism (via OLM for CRW, via templates for Che)](https://github.com/eclipse/che/issues/20178) | 2021 Q4 | @RedHat |
|:ok_hand:|[Production-ready support for VS Code editor](https://github.com/eclipse/che/issues/20500) | 2022 Q1 | @RedHat |
|:ok_hand:|[Production-ready support for JetBrains editor](https://github.com/eclipse/che/issues/20591) | 2022 Q1 | @RedHat |
|:ok_hand:|[Use of the devfile universal images in Che samples](https://github.com/eclipse/che/issues/20507) | 2021 Q4 | @RedHat |
|:ok_hand:|[User preferences-Adding External Accounts](https://github.com/eclipse/che/issues/17954) | 2022 Q1 | @RedHat |
|:ok_hand:|[CodeReady Workspaces next channel (aka midstream)](https://issues.redhat.com/browse/CRW-2081) | 2021 Q3 | @RedHat |

### Theme: Fast

|         |Feature                                   | ETA      | Owner    |
|:-------:|------------------------------------------|----------|----------|
|:runner: |[Warn users when they are trying to run a workspace that is likely to fail](https://github.com/eclipse/che/issues/20509)  | 2022 Q1  | @RedHat |
|:runner: |[Faster workspace startup experience](https://github.com/eclipse/che/issues/14879) | 2022 Q1 | @RedHat |

### Theme: Cloud Native

|         |Feature                                   | ETA      | Owner    |
|:-------:|------------------------------------------|----------|----------|
|:cloud:  |[Production-ready devfile v2 based workspaces through the DevWorkspace Operator](https://github.com/eclipse/che/issues/17307)  | 2021 Q4  | @RedHat |
|:cloud:  |[Keycloak dependency removal (users are Kube users)](https://github.com/eclipse/che/issues/19182)  | 2021 Q4  | @RedHat |
|:cloud:  |[Better workspace startup failure metrics](https://github.com/eclipse/che/issues/20261)  | 2021 Q4  | @RedHat |


# Past Releases

A new Che stable version is released every 3 weeks. The full list as well as the details of every single releases is available [on the GitHub release page](https://github.com/eclipse/che/releases/latest).