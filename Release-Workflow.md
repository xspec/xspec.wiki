This is the workflow for releasing a new version of XSpec:

1. Prepare the release

   1. Write release notes (draft)
   1. Create a pull request [removing](#updating-pomxml) `SNAPSHOT` from the version of `pom.xml` and merge it into `master`

1. Release it

   1. [Deploy](Deploy-XSpec-artifact-to-Maven-Central) the XSpec artifact to Maven Central
      * This step must be done immediately before publishing the release so that we can fix any error in `pom.xml` which can be found only by deploying the artifact
   1. Publish the release at [Releases](https://github.com/xspec/xspec/releases) page
   1. [Promote](#promoting-the-release) the release

1. Prepare the next development

   1. Close the [project](https://github.com/xspec/xspec/projects) and the [milestone](https://github.com/xspec/xspec/milestones) related to the release
   1. Create the project and the milestone for the next release

1. Start the next development
   1. Create a pull request [incrementing](#updating-pomxml) the version (with `SNAPSHOT`) of `pom.xml` and merge it into `master`
   1. Create a pull request [updating](#updating-oxygen-add-on) the Oxygen add-on and merge it into `master`

## Updating pom.xml

We increment `<version>` in [pom.xml](https://github.com/xspec/xspec/blob/master/pom.xml) in the following steps:

Assume that we've done with v1.1.0 and now we're starting v1.2.0 development.

1. Set the snapshot version to `<version>1.2.0-SNAPSHOT</version>` and merge it immediately into `master` (the snapshot version is the development version leading to the official release version v1.2.0 according to [this maven guide](https://maven.apache.org/guides/getting-started/index.html#What_is_a_SNAPSHOT_version)).

1. Just before the official release XSpec v1.2.0, we create another pull request with `<version>1.2.0</version>` in the `pom.xml` file. This is the official release version. This pull request will be the last pull request to be merged into master before the release.

1. Now assume we're moving on to v1.3.0 development. As soon as we start development on XSpec v1.3.0 (typically few days later after the release of v1.2.0), we can create another pull request with `<version>1.3.0-SNAPSHOT</version>`.

## Updating Oxygen add-on

* Update `oxygen-addon.xml`
  * Update `xt:location` to the released commit
  * Increment `xt:version`
* Update `editors/oxygen/add-on/description/latest.xhtml`

## Promoting the release

- Post a message on the [XSpec mailing list](https://groups.google.com/forum/#!forum/xspec-users)
- Promote the new release on [xml.com](https://www.xml.com/news/submit-news-item/)
- Post a message on the [xml mailing list](http://lists.xml.org/archives/xml-dev/)
- Ask users to tweet about the new release
