## Prerequisites
In order for the steps below to be successful, you need:

* SSH keys setup with github (if you are working behind a firewall, set the proper proxies)
* C, C++11 compiler (this was tested with GCC9.2.0);
* CMake >= 3.11.0;
* Bash >= 3.2.57.
* Python (min version TBD)

<!---------------------------------------------------->
## 1. Prep

(a) Create (or choose) a directory where you want to clone all repos, e,g.:

```bash
mkdir $HOME/pressio_repos
```

(b) To make things easier and cleaner below, create environment variables:

```bash
export PRESSIO_REPOS=$HOME/pressio_repos
export PRESSIO_BUILDS=$HOME/pressio_builds
```

(c) Unless you already have them, set the following compilers environment variable:

```bash
export CC=<path-to-your-C-compiler>
export CXX=<path-to-your-CXX-compiler>
```
These are needed because `CC` and `CXX` are used to do all the builds. 

<!---------------------------------------------------->
## 2. Cloning

Clone the needed repos as follows:

```bash
cd ${PRESSIO_REPOS}

git clone git@github.com:Pressio/pressio.git
cd pressio; git checkout v0.2.1; cd -

git clone git@github.com:Pressio/pressio-builder.git
cd pressio-builder; git checkout master; cd -
```

<!---------------------------------------------------->
## 3. Install TPLs

### Eigen and GTest
Run the following command: 

```bash
cd ${PRESSIO_REPOS}/pressio-builder
./main_tpls.sh -dryrun=no --tpls=eigen,gtest --target-dir=${PRESSIO_BUILDS}
```
This will build/install GTest and install Eigen. Since Eigen is header-only, nothing is built, the installation process is simply a clone of the Eigen headers. This step should create a directory tree as follows: 
```bash
${PRESSIO_BUILDS}/gtest/install
                        build
                        googletest
${PRESSIO_BUILDS}/eigen/install
                        3.3.7.tar.bz2 
                        eigen-eigen-323c052e1731
```

<!---------------------------------------------------->
## 4. Build tests and unit-tests in `pressio`
Now that all the TPLs are installed, do the following: 
```bash
cd ${PRESSIO_REPOS}/pressio-builder

./main_pressio.sh --dryrun=no --pressio-src=${PRESSIO_REPOS}/pressio \
--target-dir=${PRESSIO_BUILDS} --build-mode=Debug --wipe-existing=no \
--cmake-generator-name=default \
--eigen-path=${PRESSIO_BUILDS}/eigen/install \
--gtest-path=${PRESSIO_BUILDS}/gtest/install
```
If successful, you will get: 
```
${PRESSIO_BUILDS}/pressio/{install, build}
```
Remember that sources are all located under `${PRESSIO_REPOS}` and all builds/installations are under `${PRESSIO_BUILDS}`.
Also remember that the `pressio` source is in `${PRESSIO_REPOS}/pressio`. 
