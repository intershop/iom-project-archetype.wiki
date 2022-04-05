# Migration notes
This migration guide will outline all steps that have been completed to migrate iom-project-archetype between new IOM minor releases. 

**Important:** The document is not intended to replace the general IOM migration guidelines or release notes. The target audience are users / projects that have used iom-project-archetype to bootstrap their projects and wish to keep that project structure up-to-date with our recommended structure. 

## 1.0.1 to 2.0.0 / IOM 3.7 to 4.0
See PR #5 https://github.com/intershop/iom-project-archetype/pull/5/files
### Bugfixes
- a typo in the assembly descriptor prevented images / pdf includes from being included in the assembly / images. Fixed in [commit afbeeb0](https://github.com/intershop/iom-project-archetype/commit/afbeeb09b6dae4442e95bbf5847bd32382a03f78)
- added devenv.user.properties to .gitignore file by default
### Dependencies
- wildfly upgrade to 26.0.1.Final
- switch from caas2docker to project2docker
### Build process
Due to the switch from two images ("iom-app", "iom-config") to a single image ("iom") the "docker" build profile had to be adjusted. Multiple properties and environment variables were renamed to be compatible with the new build process. Please check the required changes in the linked [pull request](https://github.com/intershop/iom-project-archetype/pull/5/files#diff-976f3bd796e4d3a6bb6bdb1d39336860e7bc4d10b9ad93ebca24e01db902cc4f).
## 1.0.0 to 1.0.1 / IOM 3.6 to 3.7
See PR #4 https://github.com/intershop/iom-project-archetype/pull/4/files
### Dependencies
- wildfly upgrade to 25.0.1.Final
- there was a package split of resteasy-jaxrs - see https://issues.redhat.com/browse/WFLY-14812
- upgraded reflections to 0.10.2 (see PR - code changes necessary in example classes)
- implicit dependency to guava has been removed - side effect of the reflections upgrade (see PR - code changes necessary in example classes)
