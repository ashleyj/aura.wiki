###Dependencies

For Linux apt based distributions, the following packages should be enough to build Aura

`build-essential gcc-multilib g++-multilib openjdk-7-jdk zlibc`
 
For all other operating systems and other Linux distributions, the following non-exhaustive list has been tested:
* g++ 4.8.5
* gcc 4.8.5
* libc6-dev
* zlibc 1.2.7
* patch 2.7.1 (higher versions of 'patch' have caused build errors)
* GNU Make 3.82
* cpp 4.8.5
* cmake 2.8.8+
* git 2.7.4+
* libxml2 2.9.1

### Clone the main repository

`$ git clone --recursive https://github.com/ashleyj/aura.git`

### Compile the native libraries

`$ cd aura && vm/build.sh`

### Compile LLVM libraries
This step isn't 'necessary', but required if the libraries are missing for your architecture, or you want to build using specific flags

`$ cd llvm && ./build.sh`

### Compile the java libraries

`$ ./gradlew build`

### Package everything up

`$ ./gradlew distTargz`

The resulting file will be created in build/distributions/


