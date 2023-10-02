This is the workflow for releasing a new version of XSpec:

1. Prepare the release

   1. Write release notes (draft). Most of the content is from a private generator, if AirQuick is available to run it (see [comment](https://github.com/xspec/xspec/issues/601#issuecomment-619644748)). The **New Contributors** section comes from GitHub automated release notes; insert this section under "Merged Pull Requests" heading.
   1. Create a pull request [incrementing](#version-scheme) the version (_without_ `-SNAPSHOT`) of `pom.xml` and [the Oxygen add-on](#updating-oxygen-add-on) and merge it into `master`

1. Release it

   1. [Deploy](Deploy-XSpec-artifact-to-Maven-Central) the XSpec artifact to Maven Central

      - This step must be done immediately before publishing the release so that we can fix any error in `pom.xml` which can be found only by deploying the artifact.
      - Actual deployment to Sonatype is performed automatically by a GitHub Actions [workflow](https://github.com/xspec/xspec/blob/master/.github/workflows/maven-deploy.yml).

   1. Publish the release at [Releases](https://github.com/xspec/xspec/releases) page
   1. [Promote](#promoting-the-release) the release

1. Prepare the next development

   1. Close the [milestone](https://github.com/xspec/xspec/milestones) related to the release
   1. Create the milestone for the next release

1. Start the next development
   1. Create a pull request [incrementing](#version-scheme) the version (_with_ `-SNAPSHOT`) of `pom.xml` and merge it into `master`

## Version scheme

The version number consists of three parts, `X.Y.Z`. Use the `Z` part for pre-releasing:

- Whenever a commit is made into the `master` branch, deploy it to Sonatype as `X.Y-SNAPSHOT`.

  - Omit the `Z` part for simplicity. (See [this](https://stackoverflow.com/a/47065909/11853330) for Maven version comparison.)
  - Deployment is performed automatically by a GitHub Actions [workflow](https://github.com/xspec/xspec/blob/master/.github/workflows/maven-deploy.yml).

- Whenever a notable change is made into the `master` branch, increment `Z` in `oxygen-addon.xml` and update the [add-on changelog](https://github.com/xspec/xspec/blob/fc3d36262a3415211ceca4f686e6f4dac8b1df22/editors/oxygen/add-on/description/latest.xhtml#L16-L52).

  - Do not push a _git_ tag. Do not publish a GitHub pre-release. Do not announce it.

- When we want to release a stable version, perform this procedure:
  1. Increment `Z` in `oxygen-addon.xml`.
  2. Notify the [XSpec discussion list](https://groups.google.com/g/xspec-users) of the upcoming `X.Y` release. (Ignore the `Z` part for simplicity.)
  3. After a while, increment `Z` and release it:
     1. Write `X.Y.Z` (without `-SNAPSHOT`) to `oxygen-addon.xml` and `pom.xml`.
     2. Push `vX.Y.Z` _git_ tag and publish `vX.Y.Z` GitHub release.
  4. Announce the availability of `vX.Y`. (Ignore the `Z` part for simplicity.)

Here's an example timeline:

|     | `master` branch commit timeline                                 | Oxygen add-on release (oxygen-addon.xml) | Maven deployment (pom.xml) | _git_ tag | GitHub Release | Release Announcement |
| --- | --------------------------------------------------------------- | ---------------------------------------- | -------------------------- | --------- | -------------- | -------------------- |
|     | Bump Maven version to start the next development                | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | ...trivial or under-the-hood changes...                         | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | Notable feature or fix                                          | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Release** to Oxygen add-on channel                            | `2.0.0`                                  | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | ...trivial or under-the-hood changes...                         | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | Notable feature or fix                                          | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Release** to Oxygen add-on channel                            | `2.0.1`                                  | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | ...trivial or under-the-hood changes...                         | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | Notable feature or fix                                          | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Release** to Oxygen add-on channel                            | `2.0.2`                                  | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | ...trivial or under-the-hood changes...                         | (unreleased)                             | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Release** to Oxygen add-on channel (Stable Release Candidate) | `2.0.3`                                  | `2.0-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Stable Release**                                              | `2.0.4`                                  | `2.0.4`                    | `v2.0.4`  | `v2.0.4`       | `v2.0`               |
|     | Bump Maven version to start the next development                | (unreleased)                             | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | ...trivial or under-the-hood changes...                         | (unreleased)                             | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | Notable feature or fix                                          | (unreleased)                             | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Release** to Oxygen add-on channel                            | `2.1.0`                                  | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | ...trivial or under-the-hood changes...                         | (unreleased)                             | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | Notable feature or fix                                          | (unreleased)                             | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Release** to Oxygen add-on channel                            | `2.1.1`                                  | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | ...trivial or under-the-hood changes...                         | (unreleased)                             | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Release** to Oxygen add-on channel (Stable Release Candidate) | `2.1.2`                                  | `2.1-SNAPSHOT`             | (none)    | (none)         | (none)               |
|     | **Stable Release**                                              | `2.1.3`                                  | `2.1.3`                    | `v2.1.3`  | `v2.1.3`       | `v2.1`               |

## Updating Oxygen add-on

See the latest comment in [`oxygen-addon.xml`](https://github.com/xspec/xspec/blob/3bdf22699bf6dc0257cc28e3879782ac30fa96fe/oxygen-addon.xml#L10-L17).

## Promoting the release

- Post a message on the [XSpec mailing list](https://groups.google.com/g/xspec-users)
- Promote the new release on [xml.com](https://www.xml.com/news/submit-news-item/)
- Post a message on the [xml-dev mailing list](http://lists.xml.org/archives/xml-dev/)
- Add post on [xspec.io](https://github.com/xspec/xspec.github.io)
- Ask users to tweet about the new release
