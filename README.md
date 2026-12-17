About onnxruntime-feedstock
===========================

Feedstock license: [BSD-3-Clause](https://github.com/ramona-oss/onnxruntime-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/microsoft/onnxruntime/

Package license: MIT AND BSL-1.0

Summary: cross-platform, high performance ML inferencing and training accelerator

Current build status
====================


<table><tr>
    <td>GitHub Actions</td>
    <td>
      <a href="https://github.com/ramona-oss/onnxruntime-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/ramona-oss/onnxruntime-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-onnxruntime-green.svg)](https://anaconda.org/ramonaoptics/onnxruntime) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/onnxruntime.svg)](https://anaconda.org/ramonaoptics/onnxruntime) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/onnxruntime.svg)](https://anaconda.org/ramonaoptics/onnxruntime) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/onnxruntime.svg)](https://anaconda.org/ramonaoptics/onnxruntime) |
| [![Conda Recipe](https://img.shields.io/badge/recipe-onnxruntime--cpp-green.svg)](https://anaconda.org/ramonaoptics/onnxruntime-cpp) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/onnxruntime-cpp.svg)](https://anaconda.org/ramonaoptics/onnxruntime-cpp) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/onnxruntime-cpp.svg)](https://anaconda.org/ramonaoptics/onnxruntime-cpp) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/onnxruntime-cpp.svg)](https://anaconda.org/ramonaoptics/onnxruntime-cpp) |

Installing onnxruntime
======================

Installing `onnxruntime` from the `ramonaoptics` channel can be achieved by adding `ramonaoptics` to your channels with:

```
conda config --add channels ramonaoptics
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install onnxruntime onnxruntime-cpp
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install onnxruntime onnxruntime-cpp
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add onnxruntime onnxruntime-cpp
# for installing globally
pixi global install onnxruntime onnxruntime-cpp
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `onnxruntime` available on your platform:

<details>
<summary>With conda</summary>

```
conda search onnxruntime --channel ramonaoptics
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search onnxruntime --channel ramonaoptics
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search onnxruntime --channel ramonaoptics
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search onnxruntime --channel ramonaoptics

# List packages depending on `onnxruntime`:
mamba repoquery whoneeds onnxruntime --channel ramonaoptics

# List dependencies of `onnxruntime`:
mamba repoquery depends onnxruntime --channel ramonaoptics
```

</details>




Updating onnxruntime-feedstock
==============================

If you would like to improve the onnxruntime recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`ramonaoptics` channel, whereupon the built conda packages will be available for
everybody to install and use from the `ramonaoptics` channel.
Note that all branches in the ramona-oss/onnxruntime-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@cbourjau](https://github.com/cbourjau/)
* [@hmaarrfk](https://github.com/hmaarrfk/)
* [@janjagusch](https://github.com/janjagusch/)
* [@jtilly](https://github.com/jtilly/)
* [@traversaro](https://github.com/traversaro/)
* [@xhochy](https://github.com/xhochy/)

