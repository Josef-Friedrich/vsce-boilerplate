# vscode-extension-boilerplate

A collection of boilerplate files and templates for Visual Studio Code
Extension projects.

## Official documentation

- [API overview](https://code.visualstudio.com/api)
- [Extension Manifest](https://code.visualstudio.com/api/references/extension-manifest)
- [Webview API](https://code.visualstudio.com/api/extension-guides/webview)

## Publishing

The [publishing workflow](.github/workflows/publish.yml) builds and
publishes the extension when a stable version tag is pushed. Before the
first release, configure a Trusted Publishing policy on the [Marketplace
publisher management page](https://marketplace.visualstudio.com/manage) [/manage/publishers/joseffriedrich/trustedpublishing](https://marketplace.visualstudio.com/manage/publishers/joseffriedrich/trustedpublishing):

- **Publisher:** `JosefFriedrich`
- **Policy name:** A descriptive name, such as Release workflow.
- **Repository owner:** The exact GitHub organization or user login that owns the repository, such as `contoso`.
- **Repository:** The repository name without the owner, such as `sample-extension`.
- **Workflow:** The workflow filename under `.github/workflows`, such as `publish.yml`.
- **Environment:** If the workflow uses a GitHub environment, enter its exact name, such as `production`. Otherwise, leave this field empty.

For a private repository, run the workflow within 48 hours after creating the
policy to activate it. See Microsoft's
[Trusted Publishing documentation](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#secure-automated-publishing-to-visual-studio-marketplace).

For each release, update and commit the version in `package.json` and
`package-lock.json`, then create and push a matching tag, for example:

```sh
git tag -sa v0.2.0
git push origin v0.2.0
```

Only stable tags of the form `vX.Y.Z` are accepted; the tag must match
the version in `package.json`. The workflow builds a VSIX and publishes
it using OIDC. It does not run the full test suite.

For local publishing, `npm run publish` invokes `vsce publish` for the
version in `package.json` and requires an appropriate authentication
method. Global Azure DevOps PATs were retired on December 1, 2026. The
`vscode:prepublish` hook compiles the extension.

## License

GNU General Public License, version 3. See [LICENSE](LICENSE).
