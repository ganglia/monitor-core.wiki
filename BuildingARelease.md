### Pending changes to build and release system

Please be aware that these things may change in future releases:

* libmetrics/configure.in is to be merged into the main configure.in (on dpocock branch)
* tighten the integration between the new Ganglia web code and the monitor-core repo
 * currently in different repos
* script to automate the process of making a release (automate the steps in this doc)
 * maybe start with a script to automate testing the tarball?
* automatically derive config.in values from tag (or do the opposite)

### System requirements

* Releases are built on Debian squeeze (specifically, an amd64 64 bit machine)
* The most convenient way to replicate the environment is:

```
apt-get install autoconf automake libtool ncompress make gcc git
```

* Other packages may also be needed: please add them to the list above

### Steps

In the steps below, examples are given for building a 3.3.2 release.

1. review the changes from the last release (git diff 3.3.1 3.3.2) -
look for anything that might impact binary compatibility with existing
3rd party modules, etc

2. run git log (from the previous release) and note all the changes, add
them to the changelog (where is it now?  couldn't find it in git for
monitor-core)

3. update ganglia-web/Makefile for the new release number and tag it

4. update the pointer in monitor-core/web to point to that release tag

5. update monitor-core/configure.in, in particular:

```
GANGLIA_MAJOR_VERSION=3
GANGLIA_MINOR_VERSION=3
GANGLIA_MICRO_VERSION=2
```

and commit that change together with change log:

```
git add configure.in Changelog
git commit -m 'Prepare v3.3.2 release'
git push
```
6. build a tarball:

 * clone the repo into a fresh directory (necessary to prove that there are no untracked files, uncommitted changes or local hacks to the autotools generated files in the tree)
 * bootstrap
 * build a tarball (if you have limited net access, edit the `.gitmodules` file to use ssh before running `git submodule init`):

```
git clone ssh://git@github.com/ganglia/monitor-core.git ganglia-dist
cd ganglia-dist
git submodule init
git submodule update
./bootstrap
./configure
make dist
```
7. test the tarball

 * extract to /tmp/something
 * cd /tmp/something
 * diff tree content (find /tmp/something -type f) against the content of the previous release tarball (tar tzf)
 * run configure, make DESTDIR=/tmp/ganglia-test, ldd /tmp/ganglia-test/.../gmond, ...
 * run rpmbuild on the tarball
 * test on OpenCSW somehow?
 * run dpkg-buildpackage

If testing reveals a problem, throw away this clone, go back to the development phase and start the release process at step 1 when ready.
```
ganglia-3.3.2.tar.gz
```
8. If the tarball is good, tag the clone:

```
git tag -s -m 'Tag v3.3.2' 3.3.2
git push --tags
```
9. get a checksum of the tarball
```
sha256sum ganglia-3.3.2.tar.gz
```
10. Upload the tarball to sourceforge or github download page.

11. Update other web sites (e.g. ganglia.info).

12. Announce it on the mailing list, publish:

 * the checksum,
 * the commit number of the tag,
 * sign the email with the same PGP key used to tag
 * download links (link to the file list, not directly to the tarball, so that someone clicking the link will see any more recent tarballs)