
### Clone the main repository

`$ git clone --recursive https://github.com/ashleyj/aura.git`

### Compile the native libraries

`$ cd aura && vm/build.sh`

### Compile the java libraries

`$ ./gradlew build`

### Package everything up

`$ ./gradlew distTargz`

The resulting file will be created in build/distributions/


