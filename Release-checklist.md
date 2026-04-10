Checklist of tasks to do for every LLVM release.

## Once the release branch is created

 * Updates to the [clangd website](https://clangd.llvm.org/)
   * Go through any new config keys added in this release and [document them](https://clangd.llvm.org/config.html)
     * File an issue at https://github.com/SchemaStore/schemastore/issues to track updating the JSON schema for the config file ([example issue for clangd 17](https://github.com/SchemaStore/schemastore/issues/3725))
   * Likewise for any notable new features
 * Contribute release notes to the LLVM website
    * example: [clangd 22 release notes](https://releases.llvm.org/22.1.0/tools/clang/tools/extra/docs/ReleaseNotes.html#improvements-to-clangd)
 * Update the list of fast clang-tidy checks ([example](https://github.com/llvm/llvm-project/pull/191096))
   * Backport the updates to the release branch

## Once the LLVM release is out

 * Prepare the clangd release on our [Github releases page](https://github.com/clangd/clangd/releases)
    * Steps for doing this:
        * Go to https://github.com/clangd/clangd/actions/workflows/autobuild.yaml
        * Click "Run workflow"
        * In the "Branch" dropdown, leave the selection as `master`. (This is a branch in the `clangd` repo, and does not interfere with the fact that we can build a commit from a release branch of the `llvm-project` repo.)
        * In "Commit to build from", enter the full SHA of the appropriate tag from https://github.com/llvm/llvm-project/tags. For example, for releasing version 18.1.3, look at the tag `llvmorg-18.1.3`, and use the corresponding SHA `c13b7485b87909fcf739f62cfa382b55407433c0`.
        * In "Repository to build from", leave the contents as `llvm/llvm-project`
        * In "Release name", put the full version, e.g. `18.1.3`
        * In "Tag name", put the same version, e.g. `18.1.3`
        * In "Release description", put e.g. `Stable clangd 18.1.3 release.`
        * Click "Run workflow"
        * Wait for the builds to run. The release should be created automatically and the release packages attached to it once the build complete.
        * Test out the binaries on as many platforms as possible, e.g. running `clangd --check=/tmp/foo.cc` to ensure binaries can "run".
 * Mark the release as a stable release by unchecking the "pre-release" checkbox.
 * Mark the release as latest after couple weeks if there are no issues. This will result in new binaries being picked up by [vscode-clangd](github.com/clangd/vscode-clangd) extension and some other integrations like [chrome](https://github.com/clangd/chrome-remote-index)/[llvm](https://github.com/clangd/llvm-remote-index) remote indexers and servers.