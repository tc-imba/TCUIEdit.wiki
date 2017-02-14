## 文件
一般可以在`share/mpq/`下找到ui文件，需要修改的文件为`TriggerData.txt`和`TriggerStrings.txt`

## 修改 UI

首先修改`TriggerData.txt`  
一共有四种类型：TriggerEvents（事件），TriggerConditions（条件），TriggerActions（动作），TriggerCalls（调用）  
动作指触发器中直接建立的条目，调用指在动作中调用的二级条目，拥有一个返回值

这里先以一条Action为例：
```
YDWEWaitForLocalVariable=1,real
_YDWEWaitForLocalVariable_Defaults=2
_YDWEWaitForLocalVariable_Limits=0,_
_YDWEWaitForLocalVariable_Category=TC_WAIT
```
一般只需要以上4行，其中第一行等号前为UI名字（jass中函数名，全文件唯一）  
后面几行都需要添加下划线，如果需要将一条函数定义多次，则在最前面加一个空格。  

- 第一行第一个参数，为游戏版本，0为1.20，1为1.24；后面的参数依次为函数的参数
- Defaults中的参数为上述参数在触发器中的默认值，可以用下划线表示没有默认值
- Limits中参数为上述参数的最小/最大值，以min1，max1，min2，max2的顺序排列
- Category为该条触发对应的分类，在TriggerCategories中可以修改/新建

Example
```
MYWEDoSomethingFunction=1,real,integer,real,integer
_MYWEDoSomethingFunction_Defaults=0,1,_,_
_MYWEDoSomethingFunction_Defaults=0,_,_,_,0,1,_,10
_MYWEDoSomethingFunction_Category=TC_MYWE
```
同时在`[TriggerCategories]`中增加一个分类
```
TC_MYWE=新分类[MYWE],ReplaceableTextures\PassiveButtons\XXXXXXXXXXXXXXx.blp（填写分类图标路径）
```
此时，jass中应该有类似的一条函数
```
function MYWEDoSomethingFunction takes real A, integer B, real C, integer D returns nothing
    // Do something here
endfunction
```

然后需要修改`TriggerStrings.txt`

以上述Action为例
```
YDWEWaitForLocalVariable="等待(局部变量专用)[YDWE]"
YDWEWaitForLocalVariable="等待 ",~Time," 秒(局部变量专用)"
YDWEWaitForLocalVariableHint="当触发器内有局部变量，需要用到等待动作时，必须采用这个局部变量专用等待动作，不然触发器无法用于多人。"
```
此处UI名和上述`TriggerData.txt`中对应的必须完全相同
- 第一行为触发名称
- 第二行为触发显示内容，中间依次填入参数，参数前加一个~符号（如这里Time是触发编辑器中显示的红字）
- 第三行为提示内容

Example
```
MYWEDoSomethingFunction="随便起一个触发器名字[MYWE]"
MYWEDoSomethingFunction="第一个参数",~A,"第二个参数",~B,"第三个参数",~C,"第四个参数",~D,"。"
MYWEDoSomethingFunctionHint="上面的ABCD可以替换成自己想要的字符串"
```