Maintaining the XSpec code base requires staying up to date with code outside this repository. This page lists dependencies and provides some information about how to keep up with them.

_This page is still a work in progress._

## Ant

### Related issues and pull requests

- https://github.com/xspec/xspec/pull/1726

## BaseX

### Related issues and pull requests

- https://github.com/xspec/xspec/pull/1727

## Bats

### Related issues and pull requests

- https://github.com/xspec/xspec/pull/1558, especially https://github.com/xspec/xspec/commit/68eff1ea44b88f6dd1a20cdb8c22dd3ee31eb748

## Java

### Related issues and pull requests

- https://github.com/xspec/xspec/pull/1714

### Related XSpec wiki pages

- https://github.com/xspec/xspec/wiki/Requirements#java

## Oxygen

### Oxygen bundled components

To find out which versions of third-party components Oxygen uses:

- Check the "Component Updates" section of the "What's New in..." page. Other sections of this page might also list deprecations relevant for XSpec (e.g., Oxygen 24.0 deprecated its support for Java 8).
- Launch oXygen, select Help > About, and click the Libraries tab. This approach can be useful for confirming the version number of a component that has not been upgraded in the latest release.

### XSpec transformation scenarios in Oxygen

Check https://github.com/xspec/oXygen-XML-editor-xspec-support (or https://github.com/xspec/oXygen-XML-editor-xspec-support/commits/master/frameworks/xspec/xspec.framework) for changes in the libraries Oxygen uses when running XSpec transformation scenarios. The XSpec repo's Oxygen project file might need the same changes, for XSpec repo maintainers who want to run tests in Oxygen.

### Related issues and pull requests

- https://github.com/xspec/xspec/pull/1711
- https://github.com/xspec/xspec/pull/1556

## Saxon

### Related issues and pull requests

- Update minor version: https://github.com/xspec/xspec/pull/1652
- Soft deprecate old version: https://github.com/xspec/xspec/pull/1653
- Announce removal of old version: https://github.com/xspec/xspec/issues/1502
- Remove old version: https://github.com/xspec/xspec/pull/1533

### Related XSpec wiki pages

- https://github.com/xspec/xspec/wiki/Requirements#saxon

### Other Reference

- Saxonica release announcements: https://saxonica.plan.io/news/1

## SchXslt

### Related issues and pull requests

- https://github.com/xspec/xspec/pull/1710

## XML Calabash

### Related issues and pull requests

- https://github.com/xspec/xspec/pull/1725

## Other: Packages that dependabot watches

The [GitHub "Dependabot" feature](https://docs.github.com/en/code-security/dependabot) monitors some dependencies and automatically creates pull requests with updates.

### Configuration

- https://github.com/xspec/xspec/blob/master/.github/dependabot.yml
