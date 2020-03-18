1. Install CLion, e.g. `brew cask install clion`.
2. Install the same version of bazel that we use for Authservice compilation. See [here](https://github.com/istio-ecosystem/authservice/blob/master/build/install-bazel.sh#L5) for latest version.
   ```
   pushd /tmp
   bazel.sh#L5
   BAZEL_VERSION=0.29.1
   curl -LO https://github.com/bazelbuild/bazel/releases/download/${BAZEL_VERSION}/bazel-${BAZEL_VERSION}-installer-darwin-x86_64.sh
   chmod +x bazel-${BAZEL_VERSION}-installer-darwin-x86_64.sh
   ./bazel-${BAZEL_VERSION}-installer-darwin-x86_64.sh
   bazel --version
   popd
   ```

To finish setting up clion:
1. Launch clion
2. Answer all of the first-time prompts
3. When you get to the "Welcome to CLion" dialog box, pull down the Configure menu and choose Preferences.
4. In the Preferences dialog box, search for "plugins".
5. Install the Bazel plugin.
6. Quit CLion.
7. Start CLion.
8. On the "Welcome to CLion" dialog box, choose Import Bazel Project.
9. For the workspace, choose /Users/pivotal/workspace/authservice
10. For the Select Project View, choose Create from Scratch
11. For the project data directory, again choose /Users/pivotal/workspace/authservice
    For the project name, enter "authservice"
    For infer name from, choose Workspace
12. As a workaround for a an issue for handling dynamic linking on MacOS, follow these
    directions: https://github.com/istio-ecosystem/authservice/blob/master/bazel/boost.bzl#L60-L65
13. If the project sync fails complaining that the bazel command does not exist, then
    open the CLion Preferences and choose Bazel Settings. Change the Bazel Binary Location
    to /usr/local/bin/bazel, save the preferences
14. Click the Sync Project button to re-run Bazel.
15. If CLion did not auto-detect that this project uses git for source control, then
    open the CLion Preferences, click on Version Control, click the '+' button,
    click on the Project radio button, choose git, click OK, click OK.
16. Add some commonly used run configurations:
    Click "Add Configuration..." on the toolbar.
    Click '+' and choose Bazel Command.
    Name: Build and Run All Tests
    Target expression: //test/...
    Bazel command: test
    Bazel flags:
       --incompatible_depset_is_not_iterable=false
       --verbose_failures
       --strategy=TestRunner=standalone
       --test_output=all
    Click Apply
    Click '+' and choose Bazel Command.
    Name: Build and Run All Tests
    Target expression: //src/...
    Bazel command: build
    Bazel flags:
       --incompatible_depset_is_not_iterable=false
       --verbose_failures
    Click OK
17. Run both of the new targets that you just created to compile and run tests
