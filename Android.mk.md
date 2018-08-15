# 内容：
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
作者：NVision  
链接：https://www.jianshu.com/p/02bc60e9d471  
來源：简书  
简书著作权归作者所有，任何形式的转载都请联系作者获得授权并注明出处。  