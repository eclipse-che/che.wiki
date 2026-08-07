# Eclipse Che development life cycle

Eclipse Che follows a 3-week sprint cycle, with a new minor release after every sprint. During the last week of the current sprint, we review and prioritize the backlog to plan the following sprint.

Full details of all of the work in a specific release are included in the [release changelog](https://github.com/eclipse/che/releases/latest).

# Current sprint planning

At any time you can see what is being worked on:
- See [high level planning per sprint per team](https://github.com/orgs/eclipse-che/projects)
- See [issues in the current sprint](https://github.com/eclipse/che/labels/sprint%2Fcurrent).
- See [issues planned for the following sprint](https://github.com/eclipse/che/labels/sprint%2Fnext).
- See epics with ETA [3 months](https://github.com/eclipse/che/labels/roadmap%2F3-months), [6 months](https://github.com/eclipse/che/labels/roadmap%2F6-months) and [12 months](https://github.com/eclipse/che/labels/roadmap%2F1-year)

# Our plans for the next 6 months

`Updated: August 2026`

### Agent Sandbox

Eclipse Che integration with Agent Sandbox - https://github.com/eclipse-che/che/issues/23921

`Updated: July 2023`

### Theme: Simple

|         |Feature                                   | ETA      |
|:-------:|------------------------------------------|----------|
|:ok_hand:|[Improve Devfile editing UX](https://github.com/eclipse/che/issues/21606) | 2023 Q3 |
|:ok_hand:|[Starting workspaces from a Dockerfile](https://github.com/eclipse/che/issues/21187) | 2023 Q3 |
|:ok_hand:|[Retrieval of Devfile from Git repos without OAuth support](https://github.com/eclipse/che/issues/21951)| 2023 Q3|

### Theme: Fast

|         |Feature                                   | ETA      |
|:-------:|------------------------------------------|----------|
|:runner:| [Verify impact of 100+ concurrent startup of workspaces](https://issues.redhat.com/browse/CRW-4050) | ???? ?? |
|:runner:| [Make async storage the default option]() | ???? ?? |


### Theme: Cloud Native

|         |Feature                                   | ETA      |
|:-------:|------------------------------------------|----------|
|:cloud:| [Support for JetBrains Gateway - Remote Development environment](https://issues.redhat.com/browse/CRW-3398)|2023 Q3|
|:cloud:| [Ability to run "docker in docker"](https://github.com/eclipse/che/issues/20227)|2023 Q3|
|:cloud:| [Universal Developer Image enhancements](https://github.com/eclipse/che/issues/20799)|2023 Q3|
|:cloud:| [Use of "registry.devfile.io" devfile registry](https://github.com/eclipse/che/issues/20251)|2023 Q3|
|:cloud:| [Debugging the .NET sample with UDI doesn't work (it works with a custom image)](https://issues.redhat.com/browse/CRW-3563)|???? ??|
|:cloud:| [Kubeconfig is lost intermittently, resulting in wrong OCP user being used](https://issues.redhat.com/browse/CRW-4332)|2023 Q3|
|:cloud:| [Review / Improve Developer Sandbox workspaces metrics]()| ???? ?? |
|:cloud:| [Support multiple Dev Spaces instances running in one OpenShift cluster](https://issues.redhat.com/browse/CRW-3604)| ???? ??|
|:cloud:| [Idling support for JetBrains IDEs](https://github.com/eclipse/che/issues/20345)| ???? ?? |
|:cloud:| [Use FUSE Overlay rather than VFS for podman/buildah/docker](https://issues.redhat.com/browse/CRW-3397)| ???? ?? |

# Past Releases

A new Che stable version is released every 3 weeks. The full list as well as the details of every single release are available [on the GitHub release page](https://github.com/eclipse/che/releases/latest).