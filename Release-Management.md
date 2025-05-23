# Introduction

This document provides an overview of the ThorVG release management. The information about ThorVG's official release managers are as follows:

### ThorVG
* [Hermet Park](https://github.com/hermet)
* [Mira Grudzinska](https://github.com/mgrudzinska)

### ThorVG.Web
* [Jinny You](https://github.com/tinyjin)

# Versioning / Release Policy

ThorVG uses a versioning system with three levels: **Major**, **Minor**, and **Micro**. Each level has the following significance:

## Major

The Major version represents the generation of ThorVG, and each Major version may differ entirely in design concept, features, API, and ABI compatibility. Simply put, it can be considered a completely different software.

The Major version is typically released after years of development, after several minor version updates, marking a significant shift in the revolutionary  concept. Currently, ThorVG is in its 0th generation, and when it evolves to the 1st generation, compatibility between versions 0 and 1 may be entirely broken.

## Minor

The primary purpose of a Minor version is to introduce new features, improve existing ones, and deliver higher levels of stability and performance. Minor version updates typically reflect improvements made over a **three-month** development period, including feature enhancements, the addition of new features (APIs), API deprecations, or removals (limited to Experimental APIs). Minor updates do not allow API/ABI breaks, except for Experimental APIs, and must carefully avoid introducing regression bugs where previously functioning features are broken. 

Since Minor versions may include significant feature improvements or changes, it is important to provide notifications about these updates to developers integrating the ThorVG library. Please note this as a [Reference](https://github.com/thorvg/thorvg/releases/tag/v0.15.0).

## Micro

The Micro version is updated to improve software stability by addressing bugs. In some cases, patches for performance improvements, functionality enhancements, or portability updates may also be included in a micro version update. However, these changes must naturally improve the software without requiring API additions or modifications. It is essential to consider that developers using ThorVG should not need to modify or upgrade their development infrastructure to integrate a new micro version. In other words, patches that would necessitate such changes wouldn't be recommended in micro version updates. 

Please ensure that patches causing side effects are not included in this release. If such a patch is identified during testing, you can:

1. Immediately address and include the fix and release.
2. Report the issue and delay the release.
3. Report the issue, exclude the patch and release.

For option 3, please note that excluding the patch might complicate the management of the release branch, so it should be considered only as a last resort.

Since ThorVG in its 0th generation follows a fast and frequent development and deployment policy, Micro updates are typically **released weekly** to include bug fixes. However, if there are few or trivial improvements during a given week, the update may be skipped. In cases where critical issues affecting real products using ThorVG need urgent resolution, an unplanned release can be performed immediately upon user request. Such actions are determined on a case-by-case basis through collaboration with the release manager. Please note this as a [Reference](https://github.com/thorvg/thorvg/releases/tag/v0.15.5).

# ThorVG Release Task Process

## 0. Cherry-Pick Patches

For the release, the necessary patches are cherry-picked from the **main** branch to the branch designated for release. During this process, conflicts may arise if the patches do not merge smoothly. In such cases, you can either resolve the issues directly by your side, or seek assistance from the commit author with delaying the release. Alternatively (though not recommended), you could report the issue and skip applying the patch for now, with the plan to address it later.

Once all the necessary patches have been cherry-picked, please update the version. You can modify the `meson.build` file with the new version information:

```
project('thorvg',
        'cpp',
        default_options : ['buildtype=debugoptimized', 'b_sanitize=none', 'werror=false', 'optimization=3', 'cpp_std=c++14', 'strip=true'],
        version : '0.15.5', <--- bump up version
        license : 'MIT')
```

## 1. Build & Functional Test
### a. Basic
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true
```
Check Points:
* Build Error, Warnings
* Examples All (SW)
* Examples Lottie (SW)   //Test with multiple Lottie presets
* Examples SVG (SW)
* Examples All (GL)
* Examples ALl (WG)

### b. SIMD & OpenGL ES
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dsimd=true -Dextra="expressions, opengl_es"
```
Check Points:
* Examples Lottie (SW)

### c. Lottie Expressions Disable
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dextra=""
```
Check Points:
* Examples Lottie (SW)

### d. Static Loaders
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dstatic=true
```
Check Points:
* Any Compile Warnings / Errors

### e. Threading Off
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dthreads=false
```
Check Points:
* Any Compile Warnings / Errors

### f. Threading Off + Static Loaders
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dthreads=false -Dstatic=true
```
Check Points:
* Any Compile Warnings / Errors

## 2. Memory Violation Test

### a. Basic
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dexamples=true -Dtests=true -Db_sanitize="address,undefined"
```
Check Points:
* Test Pass & Sanitizer Error Report
* Examples All (SW) & Sanitizer Report
* Examples All (GL) & Sanitizer Report
* Examples All (WG) & Sanitizer Report

### b. Static Loaders
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dexamples=true -Dtests=true -Db_sanitize="address,undefined" -Dstatic=true
```
Check Points:
* Test Pass & Sanitizer Error Report
* Examples PictureJpg, PicturePng, PictureWebp (SW) & Sanitizer Report
* Examples PictureJpg, PicturePng, PictureWebp (GL) & Sanitizer Report
* Examples PictureJpg, PicturePng, PictureWebp (WG) & Sanitizer Report

### c. Threading Off
```
& meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dexamples=true -Dtests=true -Db_sanitize="address,undefined" -Dthreads=false
```
Check Points:
* Test Pass & Sanitizer Error Report
* Examples All (SW) & Sanitizer Report
* Examples All (GL) & Sanitizer Report
* Examples All (WG) & Sanitizer Report

### d. Static Loader + Threading Off
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dexamples=true -Dtests=true -Db_sanitize="address,undefined" -Dthreads=false -Dstatic=false
```
Check Points:
* Test Pass & Sanitizer Error Report
* Examples PictureJpg, PicturePng, PictureWebp (SW) & Sanitizer Report
* Examples PictureJpg, PicturePng, PictureWebp (GL) & Sanitizer Report
* Examples PictureJpg, PicturePng, PictureWebp (WG) & Sanitizer Report

## 3. Threading Violation Test

### a. Default 
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dexamples=true -Dtests=true -Db_sanitize="thread"
```
Check Points:
* Test Pass & Sanitizer Error Report
* Examples All (SW) & Sanitizer Report
* Examples All (GL) & Sanitizer Report
* Examples All (WG) & Sanitizer Report

### b. Static loaders
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dexamples=true -Dtests=true -Db_sanitize="thread" -Dstatic=false
```
Check Points:
* Test Pass & Sanitizer Error Report
* Examples PictureJpg, PicturePng, PictureWebp (SW) & Sanitizer Report
* Examples PictureJpg, PicturePng, PictureWebp (GL) & Sanitizer Report
* Examples PictureJpg, PicturePng, PictureWebp (WG) & Sanitizer Report

## 4. Portability Test

Since ThorVG is a portable library, it needs to be tested on multiple platform targets to ensure compatibility. As part of the release process, it is recommended to perform build and runtime tests on at least three platforms: **Mac**, **Ubuntu**, and **Windows** for now. However, if conducting full tests on every platform is too challenging, an alternative approach could be to perform all tests on one primary platform and only execute basic test on the other platforms as a compromise. Here is the recommended basic test:

```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dtests=true
```
Check Points:
* Build Error, Warnings
* Test Pass
* Example Lottie (SW)
* Example Lottie (GL)
* Example Lottie (WG)

## 5. Release

Everything is okay, Tag the new version and push the updated branch & tag to the remote branch on the server. After that, you can release the new version through the [Github release](https://github.com/thorvg/thorvg/releases) page.

# Synchronizing to Web/Viewer

TBD
