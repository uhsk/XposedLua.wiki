### :speech_balloon: 说明

Lua脚本中的`XposedHelpers`对象支持。支持的API请参阅：[XposedHelpersLib.kt](https://github.com/uhsk/XposedLua/blob/develop/app/src/main/java/io/github/uhsk/lua/lib/XposedHelpersLib.kt#L43-L95)

### :mag: 参阅

写了很多，还不如直接去看Xposed的官方文档，基本保持了Xposed原生写法。

官方文档：<https://api.xposed.info/reference/de/robv/android/xposed/XposedHelpers.html>

#### :bulb: 示例1

```lua
local applicationClass = XposedHelpers.findClass('android.app.Application', classLoader)
```

#### :bulb: 示例2

```lua
XposedHelpers.findAndHookMethod('android.app.Application', loadPackageParam.classLoader, 'onCreate', {
    beforeHookedMethod = function(methodHookParam)
    end,
    afterHookedMethod = function(methodHookParam)
    end
})
```

#### :bulb: 示例3

```lua
XposedHelpers.findAndHookMethod('android.app.Application', loadPackageParam.classLoader, 'onCreate', {
    -- 替换函数
    replaceHookedMethod = function(methodHookParam)
    end
})
```

### :rotating_light: 注意

`findAndHookMethod`的最后一个参数会根据方法的名称进行推断，如果存在`replaceHookedMethod`则不会继续进行加载。具体详细可参阅代码：[UtilLuaValue](https://github.com/uhsk/XposedLua/blob/develop/app/src/main/java/io/github/uhsk/lua/utils/UtilLuaValue.kt#L47)