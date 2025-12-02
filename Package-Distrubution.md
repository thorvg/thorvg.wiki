## MSYS2
1. Fork the MINGW repo(https://github.com/msys2/MINGW-packages/tree/master) & make the repo up to date.
```
$ git remote add upstream https://github.com/msys2/MINGW-packages.git
$ git fetch upstream
$ git merge upstream/master
$ git push
```
2. Once done, one can update the thorvg package. For example, if the new thorvg version is 0.13.1.
```
$ git checkout -b thorvg-v0.13.1
```
3. Edit `mingw-w64-thorvg/PKGBUILD`:
> * Change the `pkgver` value line 6 with the new version: `pkgver=0.13.1`.
> * Update the sha256 sum by running this command:
> ```
> $ updpkgsums
> ```
> * Build and install the new package. 
> ```
> $ makepkg-mingw --cleanbuild --syncdeps --force --install --noconfirm
> ```
> * Test the installed package by running the tools for example.

4. If it's successful,
```
$ git commit mingw-w64-thorvg/PKGBUILD -m "thorvg; update to 0.13.1"
$ git push --set-upstream origin thorvg-v0.13.1
```
5. Make a pull request, follow the instructions, and wait for the MSYS2 maintainers' review.

## vcpkg
1. Fork the vcpkg repo(https://github.com/microsoft/vcpkg) & create a new brunch.
```
$ git clone https://github.com/your-username/vcpkg.git
$ cd vcpkg
$ git checkout -b thorvg-v0.13.1
```
2. Move to the `ports/thorvg` folder.
```
$ cd ports/thorvg
```
3. Update `vcpkg.json`.
> Change the `version` value to the new version: `0.13.1`
> ```
> "version": "0.13.1"
> ```
4. Update `portfile.cmake`.
> Figure out a new SHA512 value first. In the vcpkg folder,
> ```
> $./vcpkg install thorvg
> ```
> You might encounter a hash error as follows:
> ```
> 2c0d15d2e572156c307996c76fa4ac3444899e4283e192
> error: Failed to download from mirror set
> error: File does not have the expected hash:
> url: https://github.com/thorvg/thorvg/archive/v0.13.0.tar.gz
> File: C:\Users\rinechran\source\vcpkg\downloads\thorvg-thorvg-v0-256a1d71.13.0.tar.gz.43180.part
> Expected hash: > 256a1d717d088af458729c2eb1a11c47b845206247fb1b93d783c8418fcb3843391e7d821ec97189c72c0d15d2e572156c307996c76fa4ac3444899e4283e193
> Actual hash: > 256a1d717d088af458729c2eb1a11c47b845206247fb1b93d783c8418fcb3843391e7d821ec97189c72c0d15d2e572156c307996c76fa4ac3444899e4283e192
> ```
> Modify `portfile.cmake`, replace the `SHA512` value in `vcpkg_from_github` with the `Actual hash` value in the error message.
5. Follow the instructions to push the PR and wait for the vcpkg maintainers' review.
```
$ vcpkg x-add-version thorvg --overwrite-version //vcpkg x-add-version --all
$ git add * 
$ git commit -m "[thorvg] update to 0.13.1"
```
## Conan
1. Fork the conan-center-index repo (https://github.com/conan-io/conan-center-index) & create a new branch:
```
$ git clone https://github.com/your-username/conan-center-index.git
$ cd conan-center-index
$ git checkout -b thorvg-v0.13.2
```
2. Move to the `recipes/thorvg` recipe folder:
```shell
$ cd recipes/thorvg
```
3. Update the `config.yml` and the `all/conandata.yml` files:
> The working directory files structure looks like this:
> ```shell
> $ tree .
> .
> ├── all
> │   ├── conandata.yml
> │   ├── conanfile.py
> │   └── test_package
> │       ├── CMakeLists.txt
> │       ├── conanfile.py
> │       └── test_package.cpp
> └── config.yml
> ```
> Add the new version to the `config.yml` within the `versions` section:
> ```yaml
> versions:
>   "0.13.2":
>     folder: all
> ```
> Add the new version to the `all/conandata.yml` within the `sources` section:
> ```yaml
> sources:
>   "0.13.2":
>     url: "https://github.com/thorvg/thorvg/archive/refs/tags/v0.13.2.tar.gz"
>     sha256: "4245c401fa637452c8526c0c4448d8c7915f09a6a2e1fa85d6e9032ee610b454"
> ```
> That `sha256` value might be wrong. You can verify it by simply running a `conan create`.
> It will show which is the expected one in case of error:
> ```shell
> $ conan create . --version=0.13.2 --build=missing
> ...
> thorvg/0.13.2: Calling source() in /Users/username/.conan2/p/thorv355d0fb05902e/s/src
> thorvg/0.13.2: Downloading 80.8MB v0.13.2.tar.gz
> ERROR: thorvg/0.13.2: Error in source() method, line 103
> 	get(self, **self.conan_data["sources"][self.version], strip_root=True)
> 	ConanException: sha256 signature failed for 'v0.13.2.tar.gz' file.
>  Provided signature: 4245c401fa637452c8526c0c4448d8c7915f09a6a2e1fa85d6e9032ee610b454
>  Computed signature: 03b5dbb4c73ff221a4bd7243cc0ad377aecff4c3077f5a57ee2902e4122d3218
> ```
> Modify again the `all/conandata.yml` file by replacing the `sha256` value with the `Computed signature:` one in the error message:
> ```yaml
> sources:
>   "0.13.2":
>     url: "https://github.com/thorvg/thorvg/archive/refs/tags/v0.13.2.tar.gz"
>     sha256: "03b5dbb4c73ff221a4bd7243cc0ad377aecff4c3077f5a57ee2902e4122d3218"
> ```
4. Test it again to check that it runs OK:
> ```shell
> $ conan create . --version=0.13.2 --build=missing
> ...
> [100%] Linking CXX executable test_package
> [100%] Built target test_package
>
>
> ======== Testing the package: Executing test ========
> thorvg/0.13.2 (test package): Running test()
> thorvg/0.13.2 (test package): RUN: ./test_package
> ```
5. If it was successful, push all the changes, and open a new PR:
> Commit and push all the changes:
> ```shell
> $ git add *
> $ git commit -m "[thorvg] update to 0.13.2"
> $ git push
> ```
> Open a new PR (https://github.com/conan-io/conan-center-index/compare), and wait for the Conan maintainers' review.
6. If something went wrong, you can open a new issue on the repository (https://github.com/conan-io/conan-center-index/issues/new/choose).

## Homebrew

1. Fork the Homebrew-core repo (https://github.com/Homebrew/homebrew-core) & create a new branch. For example, if the new thorvg version is 0.15.16:

```bash
$ git clone https://github.com/your-username/homebrew-core.git
$ cd homebrew-core
$ git checkout -b thorvg-v0.15.16
```

2. Move to the `Formula` folder and create or update `thorvg.rb`:

```bash
$ cd Formula/t
```

3. For initial release, create `thorvg.rb` with the following content. For updates, edit the existing file:

> Update the `url` and `sha256` values with the new version. For example, if updating to version 0.15.16:
> 
> ```ruby
> # thorvg.rb
> url "https://github.com/thorvg/thorvg/archive/refs/tags/v0.15.16.tar.gz"
> sha256 "a7fc0aaf9e1aa5c1bc8f4f2035571ce87136a3c65fd9b3019eb25f9c58fba83c"
> ```
> 
> To calculate the SHA256 hash, download the tarball and run:
> 
> ```bash
> $ curl -L https://github.com/thorvg/thorvg/archive/refs/tags/v<VERSION>.tar.gz -o thorvg.tar.gz
> $ shasum -a 256 thorvg.tar.gz
> ```
> 
> Replace `<VERSION>` with the actual version number (e.g., `0.15.16`).
 


4. Test the formula locally:

> Run audit checks:
> 
> ```bash
> $ brew audit --strict thorvg.rb
> ```
> 
> Build and install from source:
> 
> ```bash
> $ brew tap-new your-username/thorvg
> $ brew install --build-from-source your-username/thorvg/thorvg
> $ brew test your-username/thorvg/thorvg
> ```
> 
> Run the test:
> 
> ```bash
> $ brew test thorvg
> ```

5. If the tests pass, commit and push the changes:

```bash
$ git add Formula/thorvg.rb
$ git commit -m "thorvg: update to <VERSION>"
$ git push --set-upstream origin thorvg-v<VERSION>
```

Replace `<VERSION>` with the actual version number (e.g., `0.15.16`).


6. Create a Pull Request on GitHub (https://github.com/Homebrew/homebrew-core/compare) and wait for the Homebrew maintainers' review.
