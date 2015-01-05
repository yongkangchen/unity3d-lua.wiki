1、lua代码提示功能：
[ctags lua增强](https://gist.github.com/yongkangchen/10120546), 配置参考[ctags FILES](http://ctags.sourceforge.net/ctags.html)

[ctags for sublime text](https://github.com/SublimeText/CTags)

[ctags for atom](https://atom.io/packages/atom-ctags)
***
2、lua定时器实现
```
public static void UnityCoroutine(YieldInstruction ins, LuaFunction func)
{
	Main.instance.StartCoroutine (doCoroutine (ins, func));
}

private static IEnumerator doCoroutine(YieldInstruction ins, LuaFunction func)
{
	yield return ins;
	func.Call ();
}
```
```
Main = using "Main"
local WaitForSeconds = using "UnityEngine.WaitForSeconds"
local UnityCoroutine = Main.UnityCoroutine
function SetTimeout(func, sec)
    UnityCoroutine(WaitForSeconds(sec), coroutine.wrap(func))
end
```
***
3、How to dynamically create generic C# object? (如何创建泛型对象 luainterface 版)
```
    local BetterListType = Type.GetType("BetterList`1")
    local Vector3Type = Type.GetType("UnityEngine.Vector3, UnityEngine")

    local Array = using "System.Array"
    local TypeArray = Array.CreateInstance(Type.GetType("System.Type"), 1)
    TypeArray:SetValue(Vector3Type, 0)

    local makeObj = BetterListType.MakeGenericType(BetterListType, TypeArray)

    local Activator = using "System.Activator"
    local o = Activator.CreateInstance(makeObj)

    print("BetterList: %s", o)
```
***
unity3d预设打包、预设更新、动态界面（待补充）