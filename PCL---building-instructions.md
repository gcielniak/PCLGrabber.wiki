## PCL on Windows
 * Windows 10, VS 2015, CMake 3.6.0
 * CUDA Toolkit 8.0 (compatible with VS2015)
 * OpenNI 1.5.4.0 (part of [OpenNI_NITE_Installer-win64-0.27.zip](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/simple-openni/OpenNI_NITE_Installer-win64-0.27.zip)) and OpenNI2 ([2.2](http://com.occipital.openni.s3.amazonaws.com/OpenNI-Windows-x64-2.2.0.33.zip))
 * Boost library (1.61.0)
   * Download and install the [pre-built binaries](https://sourceforge.net/projects/boost/files/boost-binaries/1.61.0/boost_1_61_0-msvc-14.0-64.exe/download). Add the following variables to the Advanced System Settings (Search/Advanced System Settings/Environment Variables.../System Variables/New...): `BOOST_INCLUDEDIR=your_path\boost_1_61_0`, and `BOOST_LIBRARYDIR=your_path\boost_1_61_0\lib64-msvc-14.0`. 
 * Eigen library (3.2.8)
   * download [sources](http://eigen.tuxfamily.org/) and then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 14 2015 Win64"`
   * open `build/Eigen.sln` and install (right-click on the INSTALL project in the Solution Explorer; you will need to run VS in the admin mode). The resulting directory will be located in `c:/Program Files/Eigen`. No need to run for `Release` as this is a header-only library. 
 * VTK library (7.0)
   * download [sources](http://www.vtk.org/download/) and then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 14 2015 Win64" -DCMAKE_DEBUG_POSTFIX=-gd`
   * open `build/VTK.sln` in the admin mode, build both Debug and Release configurations and install (INSTALL). The resulting directory will be located in `c:/Program Files/VTK`. 
 * FLANN library
   * get the latest sources `git clone git://github.com/mariusmuja/flann.git`
   - then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 14 2015 Win64" -DBUILD_CUDA_LIB=On -DBUILD_MATLAB_BINDINGS=Off -DBUILD_PYTHON_BINDINGS=Off -DBUILD_EXAMPLES=Off -DBUILD_TESTS=Off -DBUILD_DOC=Off`
   - open `flann/build/flann.sln`, build and install Debug and Release configurations. The resulting directory will be located in `c:/Program Files/flann`.
 * PCL
   * get the latest sources `git clone https://github.com/PointCloudLibrary/pcl.git`
   * download sources and then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 14 2015 Win64" -DBUILD_OPENNI2=On -DBUILD_DAVIDSDK=Off`.
   * OpenNI prevents the newer versions of VS to be used. A quick and dirty trick is to comment out the forward compatibility check in 'OpenNI/Include/XnPlatform.h' file:
   ```
		//#if _MSC_VER > 1600 // After MSVC8 (2010)
		//	#error Xiron Platform Abstraction Layer - Win32 - Microsoft Visual Studio versions above 2010 (10.0) are not supported!
		//#endif
   ```
   * open `pcl/build/PCL.sln` in the admin mode, change the configuration to Release, build (BUILD_ALL) and install (INSTALL). The required directory will be located in `c:/Program Files/PCL`.
   * building issues: example_difference_of_normals project, uint in ensenso_grabber.cpp.

## PCL on Windows - old
 * Windows 8, VS 2013, CMake 3.5.0
 * CUDA Toolkit 7.0
 * OpenNI (1.3.2.1) and OpenNI2 (2.2)
 * Boost library (1.58.0)
   * Download and install the pre-built binaries [boost_1_58_0-msvc-12.0-64.exe](http://sourceforge.net/projects/boost/files/boost-binaries/1.58.0/boost_1_58_0-msvc-12.0-64.exe/download). Add the following variables to the Advanced System Settings (Search/Advanced System Settings/Environment Variables.../System Variables/New...): `BOOST_INCLUDEDIR=your_path\boost_1_58_0`, and `BOOST_LIBRARYDIR=your_path\boost_1_58_0\lib64-msvc-12.0`. 
 * Eigen library (3.2.4)
   * download sources and then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 12 2013 Win64"`
   * open `eigen/build/Eigen.sln` and install (right-click on the INSTALL project in the Solution Explorer; you will need to run VS in the admin mode). The required directory will be located in `c:/Program Files/Eigen`. No need to run for `Release` as this is header-only library. 
 * VTK library (6.2.0)
   * download sources and then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 12 2013 Win64" -DCMAKE_DEBUG_POSTFIX=-gd`
   * open `VTK/build/VTK.sln` in the admin mode, change the configuration to MinSizeRel, build (BUILD_ALL) and install (INSTALL). The required directory will be located in `c:/Program Files/VTK`. Add the following variables to the Advanced System Settings: `VTK_DIR=c:/Program Files/VTK/lib/cmake/vtk-6.2`.
 * FLANN library
   * get the latest sources `git clone git://github.com/mariusmuja/flann.git`
   * remove all entries `-arch=sm13` from `flann/src/cpp/CMakeLists.txt`
   * add the following code to `flann/src/cpp/algorithms/kdtree_cuda_3d_index.h`
   ```cpp    
   #ifdef _WIN32
   #define WIN32_LEAN_AND_MEAN
   #endif
   ```
   - then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 12 2013 Win64" -DBUILD_CUDA_LIB=On -DBUILD_MATLAB_BINDINGS=Off -DBUILD_PYTHON_BINDINGS=Off -DBUILD_EXAMPLES=Off -DBUILD_TESTS=Off -DBUILD_DOC=Off`
   - open `flann/build/flann.sln`, change the configuration to MinSizeRel, build and install. The required directory will be located in `c:/Program Files/flann`.
 * PCL
   * get the latest sources `git clone https://github.com/PointCloudLibrary/pcl.git`
   * download sources and then `mkdir build`, `cd build`, `cmake .. -G "Visual Studio 12 2013 Win64" -DBUILD_OPENNI2=On -DBUILD_DAVIDSDK=Off`.
   * open `pcl/build/PCL.sln` in the admin mode, change the configuration to Release, build (BUILD_ALL) and install (INSTALL). The required directory will be located in `c:/Program Files/PCL`.
   * building issues: example_difference_of_normals project, uint in ensenso_grabber.cpp.

### Setup on Windows 10
 * Windows 10, VS 2013 Community, CMake 3.3.0, CUDA Toolkit 7.5, OpenNI 1.3.2.1 and OpenNI2 2.2, Boost 1.58.0, Eigen 3.5, Flann (does not require changes to `flann/src/cpp/algorithms/kdtree_cuda_3d_index.h`).
 * Windows 10, VS 2015, CMake 3.6.0, CUDA Toolkit 8.0 (supports VS2015), OpenNI 1.5.4.0 (part of OpenNI_NITE_Installer-win64-0.27.zip packaged) and OpenNI2 2.2, Boost 1.61.0, Eigen 3.5, Flann (does not require changes to `flann/src/cpp/algorithms/kdtree_cuda_3d_index.h`).

### Issues with VS2012
 * VTK library (6.2.0)
   * find all references to `WIN32` and change to `_WIN32`;
 * FLANN library
   * change code in `flann/src/cpp/flann/util/serialization.h` to:
   ```cpp
   //old line #if _MSC_VER != 1800
   #if _MSC_VER != 1800 && _MSC_VER != 1700
   BASIC_TYPE_SERIALIZER(unsigned __int64);
   #endif
   ```
   * change code in `flann/src/cpp/flann/util/params.h` to:
   ```cpp
   //throw FLANNException(std::string("Missing parameter '")+name+std::string("' in the parameters given"));
   throw FLANNException(std::string("Missing parameter"));
   ```
   * change code in `flann/src/cpp/flann/util/cude/result_set.h` to:
   ```cpp
   __device__ __host__ __forceinline__
   float infinity()
   {
       //return __int_as_float(0x7f800000);
       return 2139095040.f;
       // This seems either way to be a better solution, because infinity is a constant
   }
   ```