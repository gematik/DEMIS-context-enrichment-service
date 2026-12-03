<img align="right" alt="gematik" width="250" height="47" src="media/Gematik_Logo_Flag.png"/> <br/>    

# Release Notes CES-Service
## Release 2.0.0
- updated minor/patch versions of dependencies
- multiplatform support added

## Release 1.2.1
- optimized custom environment variables handling in helm chart
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.1.5
- arranged jvm options and resource limits
- fixed handling of falsy custom environment variables (false, 0) in helm chart
- added vex-documents to repository
- updated spring-parent to 4.1.11
- updated minor/patch versions of dependencies

## Release 1.2.0 
- updated base-image and updated from java 21 to java 25
- removed istio helm chart
- upgraded to spring-boot 4

## Release 1.1.3
- updated base image

## Release 1.1.2
- dependencies updated
- try to decode token with url encoding first
- changed loglevel for token decoding to warn
- updated Base Image

## Release 1.1.1
- no value checks for compositionId for uuid anymore
- setting new ressources in helm chart
- setting new timeouts and retries in helm chart
- updated dependencies
- Updated ospo-resources for adding additional notes and disclaimer
- new realm compatibility
- added support for MeinUnternehmenskonto


## Release 1.1.0 (20.02.2025)
- first official GitHub-Release