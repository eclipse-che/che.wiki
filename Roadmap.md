# Eclipse Che Roadmap
Eclipse Che follows a 3-week sprint cycle, with a new release after every sprint. In the unfortunate case where serious issues are found after a release, a bug fix release will follow during the next sprint. During the last week of the current sprint, we review and prioritize the backlog to plan the following sprint.

We break the major functionality into epics that have sub-issues which may span many sprints / releases. We do our best to incorporate fully complete features in a single release, but feature complexity often requires that we break functionality across multiple releases (milestones).

The epics and features that roll into a milestone are determined by pull request readiness of the feature at the time a milestone begins. In other words, we only place into a milestone features that are code complete and waiting for master-integration and testing.

Full details of all of the work in a specific release is included in the [release changelog](https://github.com/eclipse/che/releases/latest).

# Current sprint planning

At any time you can see what is being worked on:
- See [high level planning per sprint per team](https://github.com/eclipse/che/labels/kind%2Fplanning)
- See [issues in the current sprint](https://github.com/eclipse/che/labels/sprint%2Fcurrent).
- See [issues planned for the following sprint](https://github.com/eclipse/che/labels/sprint%2Fnext).
- See [PRs in code-review](https://github.com/eclipse/che/pulls?q=is%3Apr+is%3Aopen+label%3Astatus%2Fcode-review).

# Our plans for the next 3-12 months

### [Roadmap 3 months](https://github.com/eclipse/che/labels/roadmap%2F3-months)

### [Roadmap 6 months](https://github.com/eclipse/che/labels/roadmap%2F6-months)

### [Roadmap 12 months](https://github.com/eclipse/che/labels/roadmap%2F1-year)

# Themes
## Ease of use
### P1
* Error reporting, Diagnostic Mechanism and Troubleshooting \
We have found that currently, diagnosing problems in Che is quite difficult. Our approach is to improve logging, make it easier to collect information for reporting problems and to provide guides for troubleshooting when something goes wrong
* Usage metrics
We want to collect metrics on how users are using Che in order to identify what workflows are important, what works well and what needs improvement
* Workspaces CRD and beyond
Establish a standard custom resource definition (based on the devfile format) that describes a cloud development workspace. Provide a controller that creates a Che workspace from such a definition.
* Smoother installation (good defaults)
We get many questions related to installing and configuring Che. We need to work on our installer and our documentation to make this experience smoother
* Fix dashboard workspace editing
Make it easier to create and edit workspaces. Includes great editing support for devfiles.
* Live tutorial documents
Provide tutorial documents where the user can execute actions in a Che workspace just by clicking a link in the tutorial document. We used to have this in Che 6, but need the same for Theia-based workspaces.
### P2
* On the go workspace configuration
The idea is to configure the workspace from inside the workspace, for example by adding additional plugins. Depending on the change, this might require a restart of the workspace.
* Workspace state in devfile
We would like to store more of the dynamic configuration of the workspace (for example user settings) inside the devfile in order to be able to share as much of the work environment as possible.

## Developer experience
### P1
* Dogfooding (develop Che using Che)
If we’re not using Che to develop Che, how can we convince anyone else to do so? There are a couple of roadblocks currently, for example not being able to build new images in Che. But we also need to define and simplify our processes for doing self-hosting.
* Improve quality practices for Che and Theia
This includes requiring docs PR’s for every code change and improved tests with the Theia editor (“definition of done”)
### P2
*   10 min turnaround for all changes
The process from making a code change and being able to test this change in a realistic environment must be less than 10 mins. This will encourage doing smaller, more robust changes and attract contributors beyond the core team.
* Enable new contributors 
Right now, it’s very hard to just come to the Che repo and start contributing. A developer should be able to start developing any part of Che without consulting anyone on the current development team.

## Performance
### P1
* 5s workspace startup 
Startup time should be competitive with a local IDE. Dogfooding should give us an idea what value of “5” is the correct one.
* rsync to get faster workspace boot and multi-pod workspaces
The performance of persistent volume implementations are not a good fit for a development environment. The idea is to use container-local volumes and to synchronize those volumes with persistent storage elsewhere.
* High latency user experience in the browser
The behaviour of the IDE is confusing when there is high network latency. We need to make degrade gracefully and make the user aware of the problem.
* Scalability, Performance and Working with high latency
We need to provide guidelines for what the requirements are with respect to memory, number of cores and network bandwidth and latency.
### P2
* Che plugins caching mechanism
Che plugin contents are usually downloaded from third party sites, for example a github release page. Providing a “local” cache (and possibly prepopulating it) would improve workspace startup time and improve reliability. 

## Hybrid Cloud
### P1
* Building container images in the inner loop
In order to be a true hybrid cloud IDE, we need to be able to build images inside Che. This is also necessary to do self hosting.

# Past Releases

A new Che stable version is released every 3 weeks. The full list as well as the details of every single releases is available [on the GitHub release page](https://github.com/eclipse/che/releases/latest).