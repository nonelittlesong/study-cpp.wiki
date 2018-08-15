**参考：**  
https://www.jianshu.com/p/6332418b12b1
## 怎么指定C++标准？
在build_gradle中，配置cppFlags -std  
```
externalNativeBuild {
  cmake {
    cppFlags "-frtti -fexceptions -std=c++14"
    arguments '-DANDROID_STL=c++_shared'
  }
}
```
## add_library 如何编译一个目录中所有源文件？
使用 aux_source_directory 方法将路径列表全部放到一个变量中。  
```
# 查找所有源码 并拼接到路径列表 
aux_source_directory(${CMAKE_HOME_DIRECTORY}/src/api SRC_LIST) 
aux_source_directory(${CMAKE_HOME_DIRECTORY}/src/core CORE_SRC_LIST) 
list(APPEND SRC_LIST ${CORE_SRC_LIST}) 
add_library(native-lib SHARED ${SRC_LIST})
```
## 怎么调试 CMakeLists.txt 中的代码
使用 message 方法  
```
cmake_minimum_required(VERSION 3.4.1)
message(STATUS "execute CMakeLists")
```
然后运行后在 .externalNativeBuild/cmake/debug/{abi}/cmake_build_output.txt  
