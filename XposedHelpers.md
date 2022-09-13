### 说明

Lua脚本中的`XposedHelpers`对象支持。

### 示例

```lua
local applicationClass = XposedHelpers.findClass('android.app.Application', classLoader)
```

### 参阅

写了很多，还不如直接去看Xposed的官方文档，基本保持了Xposed原生写法。

官方文档：<https://api.xposed.info/reference/de/robv/android/xposed/XposedHelpers.html>