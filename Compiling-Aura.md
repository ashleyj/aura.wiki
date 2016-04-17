
### Clone the main repository

`$ git clone --recursive https://github.com/ashleyj/aura.git`

### Compile the native libraries

`$ cd aura && vm/build.sh`

### Compile LLVM libraries
This step isn't 'necessary', but required if the libraries are missing from your architecture, or you want to build using specific flags

`$ cd llvm && ./build.sh`

### Compile the java libraries

`$ ./gradlew build`

### Package everything up

`$ ./gradlew distTargz`

The resulting file will be created in build/distributions/


