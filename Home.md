# XposedLua

## 脚本加载

模块加载的脚本路径有两个，分别是：

```lua
-- 所有的app都会加载（需要目标app有sd卡读取权限）
1. /sdcard/XposedLua/

-- 只有目标app才会加载
2. /sdcard/Android/data/${packageName}/files/xposed/
```

> 两个路径里只会加载`.lua`文件, 其他文件将会自动跳过

## 编写第一个脚本

在上面两个路径里中选择一个，然后创建一个`hello.lua`并使用文本软件写下内容：

```lua
function handleLoadPackage(loadPackageParam)
    XposedHelpers.findAndHookMethod('android.app.Application.Application', loadPackageParam.classLoader, 'onCreate', {
        beforeHookedMethod = function(methodHookParam)
            XposedBridge.log('xposed lua hook beforeHookedMethod: ' .. methodHookParam.thisObject)
        end,
        afterHookedMethod = function(methodHookParam)
            XposedBridge.log('xposed lua hook afterHookedMethod: ' .. methodHookParam.thisObject)
        end
    })
end
```

> 根据Xposed的特性，需要重新启动App



