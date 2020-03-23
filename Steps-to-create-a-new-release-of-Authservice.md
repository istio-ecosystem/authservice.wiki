1. `git tag <version_number> <commit_sha>` where version number is in the format `0.2.0` (note that there is no `v` in the version number.
1.  `git push origin <version_number>` to push the new tag.
1. On [this](https://github.com/istio-ecosystem/authservice/releases) page, click Draft a new release
1. Enter the tag name
1. As the title, use `v<version_number>`
1. Enter the description of the release notes. Consider using these section headers: New Features, Bugs Fixed, Breaking Changes, Known Limitations
1. Click Save Draft
1. Tag the image that you built, e.g. `docker tag 56b8339410b6 docker.pkg.github.com/istio-ecosystem/authservice/authservice:0.3.0-56b8339410b6`
1. If you have not already done it, create a personal access token
   1. Visit https://github.com/settings/tokens/new
   1. Fill in the Note field
   1. Check the box for `write:packages`
   1. Click Generate
   1. Copy and paste the result somewhere permanent (e.g. LastPass or a file)
1. Log in using the docker cli: `cat ~/TOKEN.txt | docker login docker.pkg.github.com -u USERNAME --password-stdin`
1. Push a build of the authservice container, e.g. `docker push docker.pkg.github.com/istio-ecosystem/authservice/authservice:0.3.0-56b8339410b6`
1. Go to https://github.com/istio-ecosystem/authservice/packages, click on `authservice`, click the `Write a description` button, and add a description like this one: `Release notes: https://github.com/istio-ecosystem/authservice/releases/tag/0.3.0`
1. Copy the url of the package that you just created, e.g. https://github.com/istio-ecosystem/authservice/packages/42399, and add it to the end of the release notes of the release that you just created, e.g. `The container image for this release can be found here: https://github.com/istio-ecosystem/authservice/packages/42399`
1. When you are ready to pusblish the DRAFT release, edit that release and click the Publish Release button.