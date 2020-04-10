## Pre-Flight Checks
1. Before starting, consider whether all of the related github issues have been tested (aka story acceptance has been performed).
1. Make sure the commit of master that you want to release has passed tests on CI: https://github.com/istio-ecosystem/authservice/actions
1. Check to ensure that any project documentation related to those new features/bugs has been updated as part of those commits, if needed.
1. Make sure that the auto-generated docs are up to date using `make docs` from the top-level directory of the repo. Commit and push the readme file if there were any changes.

## Preparing the Draft Release
1. Tag the version of the code that you want to release. `git tag <version_number> <commit_sha>` where version number is in the format `0.2.0` (note that there is no `v` in the version number). If you omit the git sha argument then git will tag the latest commit on your current branch.
1. Push the tag that you just created: `git push origin <version_number>`
1. On [this](https://github.com/istio-ecosystem/authservice/releases) page, click the Draft a New Release button
1. Enter the tag name that you just pushed. It should auto-complete.
1. As the title, use `v<version_number>` (note the `v` is prepended here).
1. Enter the release notes as the description. Consider using these section headers: New Features, Bugs Fixed, Breaking Changes, Known Limitations. Consider providing links to all of the fixed github issues. Also consider providing links to any changed documentation pages.  Here is a template to use for the release notes:

      ```
      ### New Features
      - Issue #63: Support http proxy servers when exchanging authcode for token
        - See new configuration option `proxy_uri` in [docs/README.md](docs/README.md)
      
      ### Bugs Fixed
      - Issue #79: authservice fails to exchange authorization code for access token with keycloak
      
      ### Breaking Changes
      - Note: remove this section if there are no breaking changes
      
      ### Known Limitations
      - Note: remove this section if there are no new known limitations
      
      The container image for this release can be found here: https://github.com/istio-ecosystem/authservice/packages/42399
      ```

1. Click Save Draft.
1. Tag the container image that you built, e.g. `docker tag 56b8339410b6 docker.pkg.github.com/istio-ecosystem/authservice/authservice:0.3.0-123gitShaImageWasBuiltFrom456`. By convention, use the release version number and the git sha in the tag name, as shown here.
1. If you have not already done it, create a personal access token, used to authenticate in the next step.
   1. Visit https://github.com/settings/tokens/new
   1. Fill in the Note field
   1. Check the box for `write:packages`
   1. Click Generate
   1. Copy and paste the result somewhere permanent (e.g. LastPass or a file)
1. Log in to the docker cli: `cat ~/TOKEN.txt | docker login docker.pkg.github.com -u <USERNAME> --password-stdin`
1. Push the build of the authservice container that you just tagged, e.g. `docker push docker.pkg.github.com/istio-ecosystem/authservice/authservice:0.3.0-56b8339410b6`
1. Go to [this page](https://github.com/istio-ecosystem/authservice/packages), click on `authservice` to go to the latest version of the package, click the `Write a description` button, and add a description with a pointer to the related release like this one: `Release notes: https://github.com/istio-ecosystem/authservice/releases/tag/0.3.0`
1. Copy the url of the package that you just created, e.g. https://github.com/istio-ecosystem/authservice/packages/42399, and add it to the end of the release notes of the release that you just created, e.g. `The container image for this release can be found here: https://github.com/istio-ecosystem/authservice/packages/42399`

## Publishing the Draft Release
1. Consider asking other team members to review the draft release notes for accuracy and omissions before publishing.
1. When you are ready to publish the draft release to make it public, click the Edit button for that release and click its Publish Release button.
1. Go to istio.slack.com and announce the release in the #oidc-proposal channel, and also cross-post it to the #security channel. 🎉