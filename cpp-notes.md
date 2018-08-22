# cpp notes
## string
```c++
#include <string>
using namespace std;
```
#### 长度
```c++
// c++
int len1 = str1.size();
// c
int len2 = strlen(str2);
```
#### string类IO
## struct
#### union
共用体的长度为其最大成员的长度。  
#### enum
enum可以自动转int  
int不能自动转enum  
```c++
enum spectrum {red, orange, yellow, green, blue, violet, indigo, ultraviolet);
spectrum band;
int color = blue;
band = 3; // invalid
color = 3 + red;
```
