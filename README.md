# ADM-ZIP for NodeJS

ADM-ZIP is a pure JavaScript implementation for zip data compression for [NodeJS](https://nodejs.org/).

<a href="https://github.com/cthackers/adm-zip/actions/workflows/ci.yml">
  <img src="https://github.com/cthackers/adm-zip/actions/workflows/ci.yml/badge.svg" alt="Build Status">
</a>

## About this fork (adm-zip-safe)

`adm-zip-safe` is [adm-zip](https://github.com/cthackers/adm-zip) 0.6.1 plus the fix for
[CVE-2026-116137](https://nvd.nist.gov/vuln/detail/CVE-2026-116137) / [GHSA-mv5w-h6hm-qcp7](https://github.com/advisories/GHSA-mv5w-h6hm-qcp7)
([issue #587](https://github.com/cthackers/adm-zip/issues/587)): entry names that differ textually but resolve to the same
path on disk (`./hello.txt` and `hello.txt`, `a/../x` and `x`, a file `a` next to `a/b`) are now rejected when the archive
is read, so `getEntry()` / `readAsText()` can no longer validate one entry while `extractAllTo()` writes another.

The fix is upstream [PR #588](https://github.com/cthackers/adm-zip/pull/588) plus the two follow-ups from its review. The
API is unchanged. Projects that only get adm-zip through another package can swap it in with an alias:

```json
"overrides": { "adm-zip": "npm:adm-zip-safe@0.6.2-safe.1" }
```

(`resolutions` for Yarn). This fork is meant to be temporary: switch back to `adm-zip` once a release with the fix ships.

# Installation

With [npm](https://www.npmjs.com/) do:

    $ npm install adm-zip

**Electron** file system support described below.

## What is it good for?

The library allows you to:

-   decompress zip files directly to disk or in memory buffers
-   compress files and store them to disk in .zip format or in compressed buffers
-   update content of/add new/delete files from an existing .zip

# Dependencies

There are no other nodeJS libraries that ADM-ZIP is dependent of

# Examples

## Basic usage

```javascript
var AdmZip = require("adm-zip");

// reading archives
var zip = new AdmZip("./my_file.zip");
var password = "1234567890";
var zipEntries = zip.getEntries(); // an array of ZipEntry records - add password parameter if entries are password protected

zipEntries.forEach(function (zipEntry) {
    console.log(zipEntry.toString()); // outputs zip entries information
    if (zipEntry.entryName == "my_file.txt") {
        console.log(zipEntry.getData().toString("utf8"));
    }
});
// outputs the content of some_folder/my_file.txt
console.log(zip.readAsText("some_folder/my_file.txt"));
// extracts the specified file to the specified location
zip.extractEntryTo(/*entry name*/ "some_folder/my_file.txt", /*target path*/ "/home/me/tempfolder", /*maintainEntryPath*/ false, /*overwrite*/ true);
// extracts everything
zip.extractAllTo(/*target path*/ "/home/me/zipcontent/", /*overwrite*/ true);

// creating archives
var zip = new AdmZip();

// add file directly
var content = "inner content of the file";
zip.addFile("test.txt", Buffer.from(content, "utf8"), "entry comment goes here");
// add local file
zip.addLocalFile("/home/me/some_picture.png");
// get everything as a buffer
var willSendthis = zip.toBuffer();
// or write everything to disk
zip.writeZip(/*target file name*/ "/home/me/files.zip");

// ... more examples in the wiki
```

For more detailed information please check out the [wiki](https://github.com/cthackers/adm-zip/wiki).

## Electron original-fs

ADM-ZIP has supported electron **original-fs** for years without any user interractions but it causes problem with bundlers like rollup etc. For continuing support **original-fs** or any other custom file system module. There is possible specify your module by **fs** option in ADM-ZIP constructor.

Example:

```javascript
const AdmZip = require("adm-zip");
const OriginalFs = require("original-fs");

// reading archives
const zip = new AdmZip("./my_file.zip", { fs: OriginalFs });
.
.
.
```
## Security

Please report security vulnerabilities privately. See [SECURITY.md](./SECURITY.md).

## Sponsors
<a href="https://github.com/canonical">
  <img src="https://github.com/canonical.png" width="48" height="48" alt="OWNER">
</a>
