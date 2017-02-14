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