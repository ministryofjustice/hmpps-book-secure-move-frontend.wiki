This documents the process for creating a new production release for the Book a secure move frontend application.

1. Increase the `version` property in [`package.json`](/ministryofjustice/hmpps-book-secure-move-frontend/blob/master/package.json) using [semantic versioning](https://semver.org/)
1. Create release commit ([example](/ministryofjustice/hmpps-book-secure-move-frontend/commit/30cb373d262b160dc155bdce3c90356fca3de058)) on master and push to remote
1. Create new tag with the new version number (in `vX.X.X` format)
1. Push tags to remote (`git push --tags`)
1. Document changes in GitHub as a new release ([example](/ministryofjustice/hmpps-book-secure-move-frontend/releases/tag/v2.1.0))