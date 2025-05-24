Pre-built JNI libraries can be found in https://github.com/awslabs/amazon-kinesis-video-streams-producer-sdk-java/tree/master/src/main/resources/lib and https://github.com/aws-amplify/aws-sdk-android/tree/main/aws-android-sdk-kinesisvideo/src/main/jniLibs.

Note that libraries are platform dependent. If your target machine uses a different CPU architecture than the pre-built JNI libraries, you will need to build it yourself. Follow the instructions below.

## Building JNI

The JNI source code exists in the repository:
- https://github.com/awslabs/amazon-kinesis-video-streams-producer-sdk-cpp

The JNI has dependencies:
- [Java](https://docs.aws.amazon.com/corretto/) (please make sure JAVA_HOME path is set correctly!)
- [PIC](https://github.com/awslabs/amazon-kinesis-video-streams-pic)

You will need to make sure you have the following installed on your system:
- git
- CMake
- A compiler toolchain (e.g. GCC, Clang, or MSVC)

### Building on Linux/macOS
If you have a compiler toolchain installed (e.g., GCC or Clang), build with:

```sh
git clone https://github.com/awslabs/amazon-kinesis-video-streams-producer-sdk-cpp.git
cd amazon-kinesis-video-streams-producer-sdk-cpp
mkdir build
cd build
cmake .. -DBUILD_JNI_ONLY=ON
make -j
```

> [!NOTE]
> The BUILD_JNI_ONLY flag does not exist on Producer-CPP versions 3.4.2 and earlier. For that, you can do `cmake .. -DBUILD_DEPENDENCIES=OFF -DBUILD_JNI=ON`. You will need `log4cplus` installed for that since it builds both the CPP Producer code and the JNI.

You can find the output JNI in the `build` folder. It will be called `libKinesisVideoProducerJNI.extension`, where `extension` is either `dylib` on Mac or `so` on Linux.

### Building on Windows

Open a Developer Command Prompt for Visual Studio and run the following commands:

```sh
git clone https://github.com/awslabs/amazon-kinesis-video-streams-producer-sdk-cpp.git producer
mv producer C:/
cd C:/producer
mkdir build
cd build
cmake .. -DBUILD_JNI_ONLY=ON -G "Visual Studio 17 2022"
cmake --build . --config Release
```

> [!NOTE]
> There is a file path length limit, so it is recommended to move the project to a short location such as `C:/`.

The compiled JNI library `KinesisVideoProducerJNI.dll` will be in the `Release` directory, which will get created in your `build` directory.

> [!NOTE]
> If there are issues building the JNI, please create an issue in the repo where the JNI is located.

> [!TIP]
> For more information on how JNI works, see https://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/intro.html.

## Using JNI

When running the samples or SDK, you will need to set `java.library.path` JVM option to the folder containing the JNI library so that the SDK can [load it](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/System.html#loadLibrary(java.lang.String)).

Example:
```sh
java -classpath target/...-jar-with-dependencies.jar \
  -Daws.accessKeyId=... \
  -Daws.secretKey=... \
  -Djava.library.path=$(pwd)/src/main/resources/lib/mac/ \
  -Dkvs-stream=demo-stream \
  -Dlog4j.configurationFile=log4j2.xml \
  com.amazonaws.kinesisvideo.demoapp.DemoAppMain
```

## Troubleshooting

### Unable to find JNI error

If you get an error like this:

```log
CMake Error at /opt/homebrew/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:227 (message):
  Could NOT find JNI (missing: JAVA_INCLUDE_PATH JAVA_INCLUDE_PATH2 AWT)
Call Stack (most recent call first):
  /opt/homebrew/share/cmake/Modules/FindPackageHandleStandardArgs.cmake:591 (_FPHSA_FAILURE_MESSAGE)
  /opt/homebrew/share/cmake/Modules/FindJNI.cmake:590 (find_package_handle_standard_args)
  CMakeLists.txt:204 (find_package)
```

Make sure that you have Java installed and `JAVA_HOME` is set correctly.

```bash
echo $JAVA_HOME
ls $JAVA_HOME
```
```
tree -L 1 $JAVA_HOME
/Library/Java/JavaVirtualMachines/amazon-corretto-11.jdk/Contents/Home
├── ADDITIONAL_LICENSE_INFO
├── ASSEMBLY_EXCEPTION
├── bin
├── commitId.txt
├── conf
├── include
├── jmods
├── legal
├── lib
├── LICENSE
├── man
├── README.md
├── release
└── version.txt
```

And, make sure that the JNI headers are installed.

```bash
tree $JAVA_HOME/include
```
```bash
/Library/Java/JavaVirtualMachines/amazon-corretto-11.jdk/Contents/Home/include
├── classfile_constants.h
├── darwin
│   ├── jawt_md.h
│   └── jni_md.h
├── jawt.h
├── jdwpTransport.h
├── jni.h              # <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<
├── jvmti.h
└── jvmticmlr.h
```

> [!CAUTION]
> Perform a **Clean build** after changing the environment variables by deleting the `build` and `dependency` folder since some variables are cached by CMake.

### Unsatisfied link error

Check the logs for any additional information. Things to double-check:
1. The `java.library.path` should be set to the **folder** containing JNI, not pointing to the JNI library itself.
2. Try using absolute file path

The pre-built library might be for a different bit-ness (32 vs 64 bit). Refer to [Building JNI](#Building-JNI) for instructions to build the JNI on your system.

You can run the `file` utility on the library to verify if the file is compatible with your system.

MacOS example:

If you have a Mac with Intel chip, the JNI used should look like:

```sh
file libKinesisVideoProducerJNI.dylib
libKinesisVideoProducerJNI.dylib: Mach-O 64-bit dynamically linked shared library x86_64
```

If you have a Mac with Apple Silicon chip, the JNI used should look like:
```
file libKinesisVideoProducerJNI.dylib
libKinesisVideoProducerJNI.dylib: Mach-O 64-bit dynamically linked shared library arm64
```