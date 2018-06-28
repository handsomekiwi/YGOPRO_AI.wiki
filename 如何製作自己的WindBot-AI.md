**如何製作自己的WindBot AI**<br />

**編寫前注意事項:**<br />
Windbot是由c#開發而成，編寫起來較為容易。<br />
這邊AI用的是決策樹的概念建立，用類神經網路建立比較難實現，別期待能像AIphaGO一樣會自我學習，你行你來寫。<br />

AI強的程度取決於程式員的打牌技巧，你不會打牌，可以洗洗睡了。<br />
目前AI針對對手牌組去撰寫，可以達到99%的擬真程度，沒有針對的牌組只能達到90%，
未來加入新的庫，沒有針對的可以達到95%<br />

需要的基礎編程知識 : 變量、函數、矩陣、if、for、while、class<br />

需要的工具: visual studio 2017、一台電腦<br />
Visual studio網址: <br />
[https://docs.microsoft.com/zh-tw/visualstudio/releasenotes/vs2017-relnotes](https://docs.microsoft.com/zh-tw/visualstudio/releasenotes/vs2017-relnotes)<br />

**開始**<br />
1.組一副牌組，卡組以簡單或坑beat優先，想作幻崩拳之類，你剛開始可能會被勸退<br />

我這裡把把ydk文件命名為AI_kiwi，放到windbot的decks文件夾裡。<br />

2.創建Executor<br />
Executor是你這副牌如何使用的代碼文件，在Game\AI\Decks下新建文件，命名为kiwiExecutor.cs。
並增加模板:
![image](https://github.com/handsomekiwi/windbot-for-using/blob/master/ignore%20this/wiki1.PNG)
![image](https://github.com/handsomekiwi/windbot-for-using/blob/master/ignore%20this/wiki2.PNG)
<br />
class CardId:卡組裡所有的卡 <br />
kiwiExecutor(GameAI ai, Duel duel):AI出卡的判斷邏輯<br />

3.跑跑看<br />
在[偵錯]->[WindBot屬性]填寫如下圖，開始試運行<br />
改變運行位置:<br />
![image](https://github.com/handsomekiwi/windbot-for-using/blob/master/ignore%20this/wiki4.PNG)
![image](https://github.com/handsomekiwi/windbot-for-using/blob/master/ignore%20this/wiki3.PNG)<br />
在ygopro裡建立主機後再試試，你會發現AI加入房間了，但AI甚麼牌都不出，這是因為我們没有给AI指定卡的使用方法。<br />

**WindBot只會使用牌組的Executor中指定了的卡，其他卡一律不做任何操作，除了攻擊和必發效果。**<br />

**所以我们要做的事就是給每個卡寫用法。**<br />
4.建立卡名的類別
