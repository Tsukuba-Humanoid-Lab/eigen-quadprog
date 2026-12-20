# eigen-quadprog

[![License](https://img.shields.io/github/license/jrl-umi3218/eigen-quadprog)](https://opensource.org/licenses/LGPL-3.0)
[![Hosted By: Cloudsmith](https://img.shields.io/badge/OSS%20hosting%20by-cloudsmith-blue?logo=cloudsmith)](https://cloudsmith.com)
[![CI](https://github.com/jrl-umi3218/eigen-quadprog/workflows/CI%20of%20eigen-quadprog/badge.svg?branch=master)](https://github.com/jrl-umi3218/eigen-quadprog/actions?query=workflow%3A%22CI+of+eigen-quadprog%22)
[![Documentation](https://img.shields.io/badge/doxygen-online-brightgreen?logo=read-the-docs&style=flat)](http://jrl-umi3218.github.io/eigen-quadprog/doxygen/HEAD/index.html)

eigen-quadprog lets you use the QuadProg QP solver with the Eigen3 library.

## This fork

This is the Tsukuba-Humanoid-Lab fork of [jrl-umi3218/eigen-quadprog](https://github.com/jrl-umi3218/eigen-quadprog)
(the badges above are upstream's). It is a drop-in replacement with two fixes to the solver, in the dense and the
sparse routines, Fortran and f2c:

- [`9c5deab`](https://github.com/Tsukuba-Humanoid-Lab/eigen-quadprog/commit/9c5deab156877c96cbfcef5c83b33b5e46ed5edd):
  the `vsmall` guards and the `bvec(nvl)` fix of Berwin Turlach's later QuadProg release, as in
  [quadprog](https://github.com/quadprog/quadprog).
- [`c974b21`](https://github.com/Tsukuba-Humanoid-Lab/eigen-quadprog/commit/c974b2149a53413226002f313a3ca99c1bf16fcb):
  a scale-invariant test for a new constraint that depends linearly on the active ones, and a rounding bound for
  constraint violations.

Upstream can report a feasible QP infeasible, or stop above its optimum, when variables are weighted around 1e7, as
in the step-timing QPs of IS-MPC walking with their 1e7 slack weights. With both fixes, no wrong answer remains on
20,000 random small QPs that mix unit and 1e7 weights, while the results on unweighted QPs and the run time are
unchanged. `tests/QPTest.cpp` adds five weighted QPs that fail without them.

The packages below are upstream's and do not have these fixes. To get them, build this fork from source
([Manual](#manual)) and install it in place of upstream's eigen-quadprog.

## Installing

### Ubuntu LTS (16.04, 18.04, 20.04, 22.04, 24.04)

You must first set up our package mirror:

```
curl -1sLf \
  'https://dl.cloudsmith.io/public/mc-rtc/stable/setup.deb.sh' \
  | sudo -E bash
```

You can also choose the head mirror, which will have the latest version of this package:

```
curl -1sLf \
  'https://dl.cloudsmith.io/public/mc-rtc/head/setup.deb.sh' \
  | sudo -E bash
```

You can then install the package:

```bash
sudo apt install libeigen-quadprog-dev
```

### Manual

#### Dependencies

To compile you need the following tools:

 * [Git](https://git-scm.com)
 * [CMake](https://cmake.org) >= 3.22
 * [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/)
 * [Doxygen](https://www.doxygen.nl)
 * [g++](https://gcc.gnu.org)
 * [gfortran](https://gcc.gnu.org/fortran/) (`-DUSE_F2C=OFF`)
 * [gcc](https://gcc.gnu.org) (`-DUSE_F2C=ON`)
 * [Boost](https://www.boost.org) >= 1.49, for the unit tests
 * [Eigen](https://eigen.tuxfamily.org) >= 3.2

#### Building

```sh
git clone --recursive https://github.com/Tsukuba-Humanoid-Lab/eigen-quadprog
cd eigen-quadprog
mkdir _build
cd _build
cmake [options] ..
make && make install
```

##### CMake options

 * `BUILD_TESTING` Enable unit tests building (ON/OFF, default: ON)
 * `USE_F2C` Build with fortran source code translated in C (slower runtime) (ON/OFF, default: OFF).
