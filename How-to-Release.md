Welcome to the pipelines-appservice-lib wiki!

Make sure your PR covers below:
1. Add issue that is fixed in PR description.
1. Update the package version in package.json.

After it is merged, follow release steps:
1. Go to the folder for specific package.
1. Run: npm install
1. Run: npm login
1. Run: npm run build && npm run copypackage && cd lib && npm publish