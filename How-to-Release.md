Welcome to the pipelines-appservice-lib wiki!

PR Steps:
1. Add issue that is fixed in PR description.
1. Update the package version in package.json.

Release Steps:
1. Go to the folder for specific package.
1. Run: npm install
1. Build that specific package.
1. Run: npm login
1. Run: npm run build && npm run copypackage && cd lib && npm publish