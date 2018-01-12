
***
**TaskSuit**    ： 自动化测试集，包含一个或若干个自动化测试任务Task，每一个之间互不干扰，按添加顺序执行（目前是这样）  
**Task**        ： 一个自动化测试任务的单元，其中可分为若干个Step，Step之间默认按添加顺序执行，Step之间可通过不同条件下的Action进行跳转  
**Step**        ：一个自动化测试任务，包含若干Step，Step是对若干Action的组合，使脚本更具有结构性，目前Step中不能嵌入另一个Step，在Step中的只能是Action或ActionSets  
**Action**     ：是自动化测试过程中最基本的不同类型的操作，如，点击，拖动，输入文字，识别文字图像，敲击键盘等，一个Step中的Action可以任意进行跳转，但只能跳转到其他Step的第一个Action。  
**ActionSets**: 类似于Step，其中包括了若干可以自定义的action，同时可以通过传入参数动态使用，可以方便地封装一系列操作如输入指令，登录功能，自动战斗设置  
***

## Task
参数说明（区分大小写）：
### tag:
**str** 字符串类型  不允许为中文，作为单个Task的唯一标识，不可省略，创建Action时必须带的参数,最好为任务相关英文  
e.g. "tag" : "MainStory" or "TestSkill"
### desc:
**str** 字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，创建Step时必须带的参数用于描述该Task的目标
### pretask:
**list** 列表类型 列表中可以有若干个task名，当列表中存在有一个或多个任务已经失败则该任务跳过执行直接标记为Fail  
e.g. task = Task("MainStory15",desc = u"自动主线15级后",pretask = ["MainStory"])注意大小写敏感！  

方法说明（区分大小写）：
### addSetupActionSet(actionsetname,tag,desc,mp):
此方法用于在正式执行Task之前进行一系列初始设置操作，如刷新游戏，登录账号等   
**actionsetname** : 与actionset文件名相对应   
**tag** ：该actionset在此task中的tag   
**desc** ： actionset的描述   
**mp** ： actionset的传入参数，如输入的指令   
task.addTeardownActionSet("TypeCommand",tag= "end3",desc = u"添加主线任务",mp = {'command':'$task 10000'})  
### addTeardownActionSet(actionsetname,tag,desc,mp):
此方法用于在执行完Task之后进行一系列清理操作，如清空背包等  
参数说明同上

e.g.  
`
task = Task("MainStory15",desc = u"自动主线15级后",pretask = ["MainStory"])  #创建一个新的task
task.addSetupActionSet("RefreshGame",tag="pre1",desc="RefreshGame")　＃添加setup actionset
task.addTeardownActionSet("TypeCommand",tag= "end3",desc = u"添加主线任务",mp = {'command':'$task 10000'}) #添加清理阶段的actionset
tasksuit.addTask(task) #将此任务添加到tasksuit中
step = Step("step0.5",u"Login") 
task.addStep(step)#添加step到task中
`

***
## Step
参数说明（区分大小写）：
### tag :  
*str* 字符串类型  不允许为中文，作为单个Step的唯一标识，不可省略，创建Action时必须带的参数  
eg.`"tag": "1.1" or "Step1"`
### description：
*str* 字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，创建Step时必须带的参数
用于描述该Step的功能行为
### nextStep:
*list* 预留参数，暂不可使用
### isEnd:
*bool* 暂不可使用，用于标记该step返回为True时是否为Task的最终Step

***
## ActionSet

ActionSet是一系列action的list，可带参数，主要用于简化脚本并提供对动态输入的支持  
actionset中只能存在action，action的跳转不允许跳出该actionset  
ActionSet有两种使用方式  
1.task中加入到setup和teardown中：  
 创建一个task，  
`task.addSetupActionSet()`  
`task.addTeardownActionSet()`  
2.step中添加actionset:  
 创建一个step,  
`step.addActionSet()`  
参数说明（区分大小写）:  
## ActionSet（actionsetname,tag,desc,mp）
### actionsetname:  
**str** 字符串类型 不允许为中文，与actionsets文件夹下的actionset文件名一致  
### tag：
**str** 字符串类型 不允许中文，作为该Action在上一级的唯一标识，不可省略  
### description：  
**str** 字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，用于描述该ActionSet在task或所在step中的功能行为  
### mp：  
**dict** 字典类型 用于传入参数，根据不同actionset的参数而定，以键值对的形式传参  
e.g  
`step.addActionSet("InputNamePsd",tag = "login",desc = "login input username and password", mp={'username':'autotest1','password':'123456'})`  
`step.addActionSet("TypeCommand",tag = "0.5",desc = u"获得万劫不复技能", mp = {'command':'$setskill 2099 1'})`

***

# Action
参数说明（区分大小写）：
## ClickAction(tag,desc, **kw)
点击操作，可循环  
### tag :  
`str` 字符串类型  不允许为中文，作为单个Action的唯一标识，不可省略，创建Action时必须带的参数,同一Step下的action的tag不能出现相同的情况
eg. "tag": "1.1" or "c1"
### description：
`str` 字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，创建Action时必须带的参数
用于描述该Action的功能行为
### detectRegion :
`Region`类型 必选参数，执行点击的检测区域
### imagePattern :
`Pattern|ImageName|Text` 必选参数，默认为None，检测区域检测的Pattern，当没有设置clk_region和clk_ptn参数时默认点击该pattern
### loopTime：
`int` 数值型 可选参数，默认值为1
代表该Action循环执行的次数，1为不进行循环,只执行一次
### loopSleepTime：
`int` 数值型 可选参数，默认值为1（秒）
每次循环中的一次操作执行完毕后的sleep等待时间
### loopWaitingTime：
`int` 数值型 可选参数，默认值为1（秒）
每次循环的匹配时间，0表示只检测一次
### loopRegion：
`Region`类型 可选参数，默认为None，loopTime大于0时如为空默认赋值为detectRegion
跳出循环所检测的区间
### loopPattern：
`Pattern|ImageName|Text` 可选参数，默认为None，使用循环时为空则默认赋值为imagePattern
用于检测跳出循环的条件
Pattern("name_direnjie.png").targetOffset(0,-50).similar(0.5) #主要用于设置点击位置和图片相似度
### loopType:
`0|1` 可选参数，默认为0
0：循环直到pattern消失 1：循环直到Pattern出现
### next：
`list` 列表类型 可选参数 默认为None
选择执行成功时跳转的位置，只能是当前Step的action或其他Step的开始
['Action','tag'] 或 ['Step','tag']
### saveImage：
`bool` 布尔类型 True|False 可选参数 默认与gl.SCREENCAPTUREMODE（Debug|Fail）相同
选择该操作是否截图
### failResponse:
`str` 字符串类型 
'Fail'|'Ignore' 默认为Fail，当该操作执行失败或循环次数下未满足跳出条件时终止任务，Ignore则忽视失败继续执行
### clk_region :
`Region`类型 可选参数，执行点击的区域,
### clk_ptn:
`Pattern|ImageName|Location|Text` 可选参数，执行点击的pattern


eg.
```
detectRegion = GetRealRegion( 989, 164, 148, 352)
arg = { "detectRegion": detectRegion                ,"imagePattern"  :  "test_icon_fuben.png",
        "loopWaitingTime": 0                        ,"failResponse"  :  "Ignore"            ,
        "loopRegion": gl.AREA_BTN_SKIPSTORY    ,"loopPattern"   :  "btn_skip_story.png",
        "loopTime": 50                              ,"loopType"      :  1                   }
act = ClickAction(tag = "1",desc=u"循环点击副本", **arg)
```

***
## DetectAction
用于检测某个区域内是否存在某个pattern，并根据结果进行跳转，本身不进行点击等其他操作。
### tag :  
**str** 字符串类型  不允许为中文，作为单个Action的唯一标识，不可省略，创建Action时必须带的参数
eg. "tag": "1.1" or "c1"
### description：
**str** 字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，创建Action时必须带的参数
用于描述该Action的功能行为
### detectRegion :
**Region**类型 必选参数，执行点击的检测区域
### imagePattern :
**Pattern|ImageName|Text** 必选参数，默认为None，检测区域检测的Pattern
### loopTime：
**int** 数值型 可选参数，默认值为1
代表该Action循环执行的次数，1为不进行循环,只执行一次
### loopSleepTime：
**int** 数值型 可选参数，默认值为1（秒）
每次循环中的一次操作执行完毕后的sleep等待时间
### loopWaitingTime：
**int** 数值型 可选参数，默认值为1（秒）
每次循环的匹配时间，0表示只检测一次
### loopRegion：
**Region**类型 可选参数，默认为None，loopTime大于0时不能为空
跳出循环所检测的区间
### loopPattern：
**Pattern|ImageName|Text** 可选参数，默认为None，使用循环时不能为空
用于检测跳出循环的条件
Pattern("name_direnjie.png").targetOffset(0,-50).similar(0.5) #主要用于设置点击位置和图片相似度
### loopType:
**0|1** 可选参数，默认为0
0：循环直到pattern消失 1：循环直到Pattern出现

### failResponse:
字符串类型 
'Fail'|'Ignore' 默认为Fail，当该操作执行失败或循环次数下未满足跳出条件时终止任务，Ignore则忽视失败继续执行
### saveImage：
**bool** 布尔类型 True|False 可选参数 默认与gl.SCREENCAPTUREMODE（Debug|Fail）相同
选择该操作是否截图
### successNext：
**list** 列表类型 可选参数 默认为None
选择执行成功时跳转的位置，只能是当前Step的action或其他Step的开始
['Action','tag'] 或 ['Step','tag']
### failNext：
**list** 列表类型 可选参数 默认为None
选择执行失败时跳转的位置，只能是当前Step的action或其他Step的开始
['Action','tag'] 或 ['Step','tag']

eg.
```
#action1.5
detectRegion = GetRealRegion( 645, 359, 200, 117)
arg = { "detectRegion": detectRegion               ,"imagePattern"  :  "test_baoxiang.png",
        "loopWaitingTime": 3                               ,"successNext"  :  ["action","1.6"],
        "failNext" : ["action","1.9"]                        ,"failResponse" : "Ignore",
        "loopTime":1                                       ,"loopType"      :  1}
act = DetectAction(tag = "1.5", desc = u"检测是否有宝箱", **arg)
```

***

## SleepAction
等待操作
### tag：
如上
### description：
如上
### time：
数值型 可选参数 默认为1（秒）

***

## TypeAction
键盘输入操作
### tag：
如上
### description：
如上
### key：
字符串型 可选参数 默认为None
```
eg.
#action1
arg = { "key": "`"}
act = TypeAction(tag = "1", **arg)
acts.addAction(act)
#action3
arg = { "key": Key.ENTER}
act = TypeAction(tag = "3", **arg)
acts.addAction(act)
```

***

## PasteAction
粘贴操作，类似（ctrl+v）
### tag：
如上
### description：
如上
### contents：
字符串型 可选参数 默认为None

eg.
```
#action2
contents = "$setskill 2099 1"
arg = { "contents": contents}
act = PasteAction(tag = "2", **arg)
acts.addAction(act)
```

***

## DragAction
拖拽操作
### tag :  
字符串类型  不允许为中文，作为单个Action的唯一标识，不可省略，创建Action时必须带的参数
### description：
字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，创建Action时必须带的参数
用于描述该Action的功能行为
### start:
**pattern| region| string| match| location** 拖拽的起始位置
### end:
**pattern| region| string| match| location** 拖拽的目的位置

e.g.
```
arg = { "start":GetRegionFromGrid(136),"end":GetRegionFromGrid(24)}
act = DragAction(tag = "1",desc=u"日常指引向上滑动翻一页", **arg)
step.addAction(act)
```

***

## Exec
### tag :    
字符串类型  不允许为中文，作为单个Action的唯一标识，不可省略，创建Action时必须带的参数   
### description：
字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，创建Action时必须带的参数   
用于描述该Action的功能行为   
### exp：
字符串类型 必选参数，默认值为None   
待执行的表达式，可以为若干行，用'''     '''字符串表达   
**Warning**：错误的表达式目前可能导致报错程序终止卡死，谨慎使用
目前Exec和Jump中的表达式变量都在同一作用域中

eg.
```
exp = """
a = 1
b = 2
"""
act = Exec(tag = "1",desc="execute command",exp=exp)
step.addAction(act)
```

***

## Jump
### tag :  
字符串类型  不允许为中文，作为单个Action的唯一标识，不可省略，创建Action时必须带的参数
### description：
字符串类型 可以为中文，在代码中应在字符串前加上u前缀（Unicode），默认为空，创建Action时必须带的参数
用于描述该Action的功能行为
### target：
列表类型 可选参数 默认为None
选择执行成功时跳转的位置，只能是当前Step的action或其他Step的开始
['Action','tag'] 或 ['Step','tag']
### cond：
字符串类型 必选参数
为一个赋值表达式，此处为判断表达式，根据表达式的真或假执行跳转，
当表达式为真时，跳转至target
eg.
```
act = Jump(tag = "1.2",desc="jump 2",target=["action","2"],cond="a == 2")
step.addAction(act)
#action1.4
act = Jump(tag = "1.4",desc="jump 3",target=["action","3"],cond="a == 1")
step.addAction(act)
```