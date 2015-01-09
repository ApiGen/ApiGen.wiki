The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).


# Beta (Stabilization)

* New features must be developed in feature branches
* When a feature is ready, the respective feature branch will be merged to the `master` branch
* A new release branch is created every 2 months
* Nightly builds from the current beta branch will be made available at `http://apigen.org/apigen-beta.phar`


# Stable Release

* ApiGen follows [Semantic Versioning 2.0.0](http://semver.org/spec/v2.0.0.html)
* A new stable release (X.Y+1.0) will be released after 2 months of stabilization
* Stable releases will be made available at `https://github.com/apigen/apigen/releases/download/vX.Y.Z/apigen-X.Y.Z.phar`
* The latest stable release will be made available at `http://apigen.org/apigen.phar`


# Support

A major release series such as `4.X` MUST be be supported for at least one year after the initial stable version (`5.0.0`) of the next major release series (`5.X`) is released.

The support for a minor release series such as `4.0` SHOULD end when a new minor version (such as `4.1.0`) or a new major version (such as `5.0.0`) is released.


## PHP Version Requirement

A release series of ApiGen that is actively supported MUST be compatible with all versions of PHP that are [actively supported](https://php.net/supported-versions.php) by the PHP project.

The minimum required version of PHP MAY only be bumped in a new major release of ApiGen.
