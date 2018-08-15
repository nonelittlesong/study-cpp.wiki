# 内容：
作者：NVision  
链接：https://www.jianshu.com/p/02bc60e9d471  
來源：简书  
简书著作权归作者所有，任何形式的转载都请联系作者获得授权并注明出处。  
```
LOCAL_PATH := $(call my-dir)

// 包含第三方库my_lib
include $(CLEAR_VARS)
LOCAL_MODULE :=  my_lib
LOCAL_SRC_FILES := /path_to_my_project/thirdparty/src/libmy_lib.so
include $(PREBUILT_SHARED_LIBRARY)

// 设置工程编译
include $(CLEAR_VARS)
LOCAL_MODULE := my_project
LOCAL_LDLIBS  := -landroid -lm -lz ..
LOCAL_SHARED_LIBRARIES : = my_lib
LOCAL_CFLAGS :=  -fexceptions -frtti ..
LOCAL_C_INCLUDES : = /path_to_my_project/thirdparty/include /path_to_project/. /path_to_system/*/include
LOCAL_CPPFLAGS += -std=c++11
LOCAL_PATH : = /path_to_my_project/.
LOCAL_SRC_FILES := /path_to_my_project/main.cc
include $(BUILD_SHARED_LIBRARY)

// 导入其他.mk工程
$(call import-module, ...)
```
include &(CLEAR_VARS) 与 include &（**_LIBRARY)之间是编译的一个目标。  
include &（CLEAR_VARS)这个清理动作是必须的，因为所有的编译控制文件由同一个GNU Make解析和执行，其变量是全局的
## **_LIBRARY
**PREBUILT_SHARED_LIBRARY:** 已编译的共享库.so  
**PREBUILT_STATIC_LIBRARY:** 已编译的静态库.a  
**BUILD_SHARED_LIBRARY:** 编译生成共享库.so  
**BUILD_STATIC_LIBRARY:** 编译生成静态库.a  
**BUILD_EXECUTABLE:** 编译为Native C可执行程序
## LOCAL_MODULE
编译后库的名称  
## LOCAL_SRC_FILES
库或源码的路径  
## LOCAL_C_INCLUDES
指定链接的库以及源码的头文件路径  
## LOCAL_SHARED_LIBRARIES, LOCAL_STATIC_LIBRARIES
告诉连接器，需要链接的第三方库  
## LOCAL_LDLIBS
告诉连接器，需要链接的系统库  
## $(call import-module, ...)
...表示一个包含Android.mk的路径，他的意思是，当我们需要用到这个Android.mk生成的.so或.a时，  
我们需要先编译该Android.mk所对应的工程，让它生成我们想要的库。  

