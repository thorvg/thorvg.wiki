This document provides an overview of the ThorVG release management. The information about ThorVG's official release managers are as follows:

### ThorVG
* [Hermet Park](https://github.com/hermet)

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

# Synchronizing to Web/Viewer

TBD

# ThorVG Release Task Process

### 1. Build & Functional Test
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

```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dsimd=true
```
Check Points: SIMD
* Examples Lottie (SW)
* Examples Performance (SW)

```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dextra=""
```
Check Points: Lottie Expressions Disable
* Examples Lottie (SW)

```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dstatic=true
```
Check Points:
* Any Compile Warnings / Errors
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dthreads=false
```
Check Points:
* Any Compile Warnings / Errors
```
$ meson setup build -Dengines=all -Dloaders=all -Dsavers=all -Dbindings=capi -Dtools=all -Dlog=true -Dexamples=true -Dthreads=false -Dstatic=true
```
Check Points:
* Any Compile Warnings / Errors
