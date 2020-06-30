TODO:
* Solve a bug why we can't upgrade Unity from 2018 to latest (ask on Discord for details)
* Establish a CI/CD pipeline on GitHub
* Prepare a basic test automation scenario with a few example Unit tests
  * Prepare a test automation framework for multiplayer, so that server + client can run together and test any arbitrary action
    * Create some MP test scenarios to test the synchronization of Vehicle Physics, so we cover basic issues like the previous WebSocket bug
    * Create some login test scenarios to test creating and logging in the user accounts (Note: back-end server will be probably a separate project)

# Intentions (can also organize them into hierarchy using links)

## Establish a CI/CD pipeline
* Based on the current situation of Unity and other available CI/CD products, **GitHub Actions** was chosen as a framework, because it's easily accessible, directly integrated with our preferred GitHub platform, it seems to be officially supported, and it supports declarative configuration, which makes it easy to use and maintain.
  * Personally I've had some experience with also building Unity using Travis CI in the past, but it wasn't really easy to use, required configuring custom .sh scripts that download Unity editor itself, along with implementing our own C# build scripts to be triggered by command line inside the project, had trouble configuring tests, and most importantly, I wasn't able to set up any automated deployment of the resulting binary as a Release on a GitHub repository. Feel free to ask me for details on Discord, but this would be generally a bad way forward, even though it's also free. To provide additional context, it's also possible to develop our own pipeline using custom-hosted open-source products like Jenkins, which is often used for enterprise purposes, but we don't have any knowledge about how difficult is it to set up with Unity.
* The requirement is to automatically execute the pipeline on a commit (to master branch), executing tests and displaying their success result near the commit description, and deploying specified client/server build artifacts as a new entry under Releases, which effectively provides us an unlimited hosting of files
* The marketplace of Unity actions is here: https://github.com/search?p=1&q=unity&type=Marketplace
* The main ones will be probably [Builder](https://github.com/marketplace/actions/unity-builder) and [Test Runner](https://github.com/marketplace/actions/unity-test-runner), probably requiring the [License Activation](https://github.com/marketplace/actions/unity-activate), probably set up using a secret field inside GitHub (not committed)
