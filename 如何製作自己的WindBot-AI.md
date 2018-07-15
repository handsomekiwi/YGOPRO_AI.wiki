## **編寫前注意事項:**<br />
Windbot是由c#開發而成，編寫起來較為容易。<br />
這邊AI用的是決策樹的概念建立，用類神經網路建立比較難實現，別期待能像AIphaGO一樣會自我學習，你行你來寫。<br />

AI強的程度取決於程式員的打牌技巧，你不會打牌，可以洗洗睡了。<br />
目前AI針對對手牌組去撰寫，可以達到99%的擬真程度，沒有針對的牌組只能達到90%，
未來加入新的庫，沒有針對的可以達到95%<br />

需要的基礎編程知識 : 變量、函數、矩陣、if、for、while、class<br />

需要的工具: visual studio 2017、一台電腦<br />
Visual studio網址: <br />
[https://docs.microsoft.com/zh-tw/visualstudio/releasenotes/vs2017-relnotes](https://docs.microsoft.com/zh-tw/visualstudio/releasenotes/vs2017-relnotes)<br />

## 基礎篇<br />
### 1.組一副牌組<br />
卡組以簡單或坑beat優先，想作幻崩拳之類，你剛開始可能會被勸退<br />

我這裡把把ydk文件命名為AI_kiwi，放到windbot的decks文件夾裡。<br />

### 2.創建Executor<br />
Executor是你這副牌如何使用的代碼文件，在Game\AI\Decks下新建文件，命名为kiwiExecutor.cs。
並增加模板:
```C#
using YGOSharp.OCGWrapper.Enums;
using System.Collections.Generic;
using WindBot;
using WindBot.Game;
using WindBot.Game.AI;

namespace WindBot.Game.AI.Decks
{
    [Deck("kiwi", "AI_kiwi", "kiwi")]
    public class kiwiExecutor : DefaultExecutor
    {
        public class CardId
        {
            public const int LeoWizard = 4392470;            
        }

        public kiwiExecutor(GameAI ai, Duel duel)
            : base(ai, duel)
        {            
            AddExecutor(ExecutorType.Repos, CheckRepos);           
        }

        private bool CheckRepos()
        {
            return true;
        }
    }
}
```
<br />
class CardId:卡組裡所有的卡 <br />
KiwiExecutor(GameAI ai, Duel duel):AI出卡的判斷邏輯<br />

### 3.跑跑看<br />
在[偵錯]->[WindBot屬性]填寫如下圖，開始試運行<br />
改變運行位置:<br />
![image](https://github.com/handsomekiwi/windbot-for-using/blob/master/ignore%20this/wiki4.PNG)
![image](https://github.com/handsomekiwi/windbot-for-using/blob/master/ignore%20this/wiki3.PNG)<br />
在ygopro裡建立主機後再試試，你會發現AI加入房間了，但AI甚麼牌都不出，這是因為我們没有给AI指定卡的使用方法。<br />

**WindBot只會使用牌組的Executor中指定了的卡，其他卡一律不做任何操作，除了攻擊和必發效果。**<br />

**所以我们要做的事就是給每個卡寫用法。**<br />
### 4.建立卡名的類別<br/>
WindBot只能辨識卡片密碼來操作卡片，為了方便程式的撰寫，我們把卡片密碼設給我們取的卡名<br />
```c#
public class CardId
        {
            public const int BetaTheMagnetWarrior = 39256679;
            public const int DarkHole = 53129443;
            public const int HarpiesFeatherDuster = 18144506;
            public const int SolemnStrike = 40605147;
        }
```
### 5.最簡單的Executor,讓AI會通召磁石戰士、使用神之通告<br/>
在kiwiExecutor修改如下:
```c#
public kiwiExecutor(GameAI ai, Duel duel)
            : base(ai, duel)
        {
            AddExecutor(ExecutorType.Summon, CardId.BetaTheMagnetWarrior);
            AddExecutor(ExecutorType.Activate, CardId.SolemnStrike, DefaultSolemnStrike);
            AddExecutor(ExecutorType.Repos, CheckRepos);           
        }
```
在這裡，AI在能召喚時，召喚磁石戰士。或者改成另一種寫法:
```c#
public kiwiExecutor(GameAI ai, Duel duel)
            : base(ai, duel)
        {
            AddExecutor(ExecutorType.Summon, CardId.BetaTheMagnetWarrior, WarriorSummon);                    
        }

        private bool WarriorSummon()
        {
            return true;
        }
```
在這裡，AI能召喚磁石戰士時，會根據函數的返回值來判斷是否召喚磁石戰士。<br/>

神之通告的寫法你會發現多一個DefaultSolemnStrike()函數，而我們並沒有撰寫，<br/>
這是因為我們使用DefaultExecutor.cs裡的預設函數，在這文件中，有許多已經寫好的函數，<br/>
你可以直接套用，節省開發時間。<br/>

回過頭來，介紹```ExecutorType```<br/>

**ExecutorType有如下幾種：**<br/>
    Summon:通常召喚，包含上級召喚
    SpSummon:特殊召喚，包含同調超量等規則特召，也就是不包含儀式融合等效果特召    
    Repos:改變攻守，包含反轉召喚   
    MonsterSet:怪獸卡裡側放置    
    SpellSet:魔法、陷阱卡放置，包含古遺物等作為魔限卡的放置  
    Activate:發動，包含魔限卡的發動，及怪獸卡的效果發動，和效果特召  
    SummonOrSet:對方怪獸比較強則放置，否則召喚   

### 6.Executor的順序<br/>
那出卡的先後順序呢?在這裡Executor會在每次時點檢查每張卡，如果是可以發動的，<br/>
再依序檢查每個AddExecutor()函數，直到函數值返回true或已經全部檢查完畢，<br/>
而這過程不是一次性的，發動或召喚任意卡後，會重新開始檢查。<br/>
至於如何到下一個階段呢，例如主要階段1到戰鬥階段，<br/>
答案是，所有能執行卡都檢查完畢，直到沒有函數返回true為止。

## Executor判斷函數的寫法
在前面，我們已經介紹整個AI的構成，接下來要介紹的是在7個ExecutorType裡，判斷要不要執行

### 1.一卡多個效果<br/>
现在许多卡片有多個效果，而我们要先把每個效果做區分，才能在Executor對各效果做判斷<br/>
#### 1.根據卡片的位置<br/>
參考:異色眼絕零龍<br/>
```C#
private bool OddEyesAbsoluteDragoneff()
        {            
            if (Card.Location == CardLocation.MonsterZone)
            {                
                return Duel.Player == 1;
            }
            else if (Card.Location == CardLocation.Grave)
            {               
                AI.SelectCard(CardId.OddEyesWingDragon);
                return true;
            }
            return false;
        }
```
當在場上時，在對方回合發動，在墓地時，選擇異色眼輝翼龍發動<br/>
#### 2.被動發動<br/>
像"召喚成功時"，這樣的效果敘述，以ActivateDescription==-1來判斷
#### 3.當兩個效果同一時段選擇發動<br/>
參考:鳥統士的處理<br/>
```C#
protected bool DefaultCastelTheSkyblasterMusketeerEffect()
        {
            if (ActivateDescription == AI.Utils.GetStringId(_CardId.CastelTheSkyblasterMusketeer, 0))
                return false;
            ClientCard target = AI.Utils.GetProblematicEnemyCard();
            if (target != null)
            {
                AI.SelectNextCard(target);
                return true;
            }
            return false;
        }
```
鳥統士如果是第一個效果，不發動。第二個效果選擇需要解决的對方的卡發動。
#### 4.以階段來區分<br/>
```Duel.Phase == DuelPhase.BattleStart```此效果在戰鬥階段時發動<br/>
## 2.其他細節判斷<br/>
當多個效果區分開來，在寫入自己的判斷。<br/>
例如:光之援軍<br/>
假如我们墓地手裡有萊登拿露米娜絲，沒有則拿萊登，要如何寫呢?<br/>
```c#
private bool ChargeOfTheLightBrigadeEffect()
        {
            if (Bot.HasInGraveyard(CardId.Raiden) || Bot.HasInHand(CardId.Raiden))
                AI.SelectCard(CardId.Lumina);
            else
                AI.SelectCard(CardId.Raiden);
            return true;
         }
```
其他一些判斷變量:<br/>
```Duel.Phase == DuelPhase.Main1``` 在準備階段1時<br/>
```Duel.Player == 1``` 在對手回合時<br/>
```Duel.LastSummonPlayer == 0``` 上個召喚怪獸的人是AI時<br/>
```Duel.LastChainPlayer == 0``` 上個發動連鎖的人是AI時<br/>
```Duel.Turn == 1``` 在回合為1時<br/>
```Enemy.BattlingMonster.Id == CardId.Raiden``` 當進行戰鬥的對手怪獸是萊登時<br/>
```Bot.LifePoints < 1000``` 當AI的生命值小於1000時<br/>
```AI.Utils.IsChainTarget(Card)``` 當卡片是效果對象時<br/>

## 3.AI類<br/>
在這個類別中，有許多AI專用的函數<br/>
### 1.選擇卡片<br/>
最簡單的就一個```AI.SelectCard()```<br/>
參考上列的異色眼絕零龍<br/>
### 2.帶cost或多重選擇<br/>
這種多重選擇的，需要看ygopro的選擇次數決定，<br/>
目前有```AI.SelectNextCard()```，```AI.SelectThirdCard()```，<br/>
能做到三次選擇。<br/>
以露米娜絲的效果為例，我們想讓她在墓地沒有萊登時優先丟棄萊登，否則丟棄沃爾夫等卡，然後特殊召喚萊登等調整。<br/>
```c#
 private bool LuminaEffect()
        {
            if (!Bot.HasInGraveyard(CardId.Raiden) && Bot.HasInHand(CardId.Raiden))
            {
                AI.SelectCard(CardId.Raiden);
            }
            else
            {
                AI.SelectCard(new[] {
                    CardId.Wulf,
                    CardId.Felis,
                    CardId.Minerva,
                    CardId.ThousandBlades
                });
            }
            AI.SelectNextCard(new[] {
                    CardId.Raiden,
                    CardId.Felis
                });
            return true;
        }
```
而以```new[]```的方式，AI會以當前有的卡做優先選擇。<br/>
#### 同一個連鎖上雙重SelectCard錯誤的解決<br/>
AI選擇都是用```selector```單一變數去處理，所以會用```SelectNextCard()```、```SelectThirdCard()```，去更換```selector```<br/>
，但當有同一個連鎖出現兩個SelectCard()時，就會出現錯誤，<br/>
例如當神影依。拿非利連鎖影依蜥蜴時,以下為處理方法:<br/>
影依蜥蜴送影依獸去墓地:
```c#
private bool ShaddollSquamataeff()
        {
            ShaddollSquamata_used = true;
            if (Card.Location == CardLocation.Grave)
            {
                if(AI.Utils.ChainContainsCard(CardId.ElShaddollConstruct))
                {                    
                   AI.SelectNextCard(CardId.ShaddollBeast);                                   
                }
                else
                {
                   AI.SelectCard(CardId.ShaddollBeast);                  
                }
            }            
            return true;
        }
```
影依。拿非利送影依隼去墓地:
```c#
private bool ElShaddollConstructeff()
        {
           AI.SelectCard(CardId.ShaddollFalco);
            return true;
        }
```
### 3.選擇表側形式<br/>
```AI.SelectPosition(CardPosition.FaceUpAttack)```選擇表側表示攻擊<br/>
### 4.選擇位置<br/>
在新大師規則下，多了Link召喚，位置的選擇變得十分重要，目前只有選擇一種位置。<br/>
```AI.SelectPlace(Zones.z0)```選擇0號位<br/>
以下是實際位置號碼<br/>
```
--------------------------------
魔法陷阱區 |4|3|2|1|0|
主要怪獸區 |4|3|2|1|0|  場地區|5|
額外怪獸區   |6| |5|
額外怪獸區   |5| |6|
主要怪獸區 |0|1|2|3|4|  場地區|5|
魔法陷阱區 |0|1|2|3|4|
-----------AI視角----------------
```
### 5.AI.Utils類<br/>
在這類別中，有許多已經寫好的函數，方便AI抓卡，例如:<br/>
```AI.Utils.GetBestEnemyCard();```回傳最強的敵方卡<br/>
```AI.Utils.GetBestEnemyMonster(true, true);```第一個引數是是否只抓表側表示的卡，第二個是只抓能被指定的卡<br/>
```AI.Utils.ChainContainsCard(CardId.Raiden);```回傳萊登是否在連鎖中<br/>
## 4.ClientCard類<br/>
```ClientCard```是卡片的一個物件，紀錄卡片相關訊息<br/>
之前的判斷卡片位置的```Card```就是```ClientCard```的一種實例<br/>
以下列出一些常用訊息:<br/>
```Card.Attack```卡片的攻擊力<br/>
```Card.Defense```卡片的守備力<br/>
```Card.HasLinkMarker(LinkMarker.Top)```回傳卡片是否有link上<br/>
```Card.LinkCount```卡片的link數<br/>
```Card.IsAttack()```回傳卡片是否攻擊表示<br/>
```Card.IsDisabled()```回傳卡片是否無效<br/>
```Card.IsFaceup()```回傳卡片是否表側表示<br/>
```Card.Level```卡片的星數<br/>
```Card.Race```卡片的種族<br/>
```Card.Location```卡片的位置<br/>
```Card.Attribute```卡片的屬性<br/>
舉一個例子，我們想讓哥布林德伯格在手裡時，有了這張卡以外的四星怪獸才召喚:
```c#
private bool GoblindberghSummon()
        {
            foreach (ClientCard check in Bot.Hand.GetMonsters())
            {
                if (!check.Equals(check) && check.Level == 4)
                    return true;
            }
            return false;
        }
```
還有一件事要注意:有些函數會返回```ClientCard```物件，例如<br/>
```AI.Utils.GetBestEnemyMonster(true, true)```<br/>
```Enemy.BattlingMonster```<br/>
而當沒有符合條件時會返回```Null```,如果你的寫法是有讀取卡片訊息，<br/>
會造成非法讀取，使程序錯誤<br/>
以下是錯誤寫法:
```c#
if (Enemy.BattlingMonster.Attack > 1000)
    return true;
```
應改成:
```c#
if (Enemy.BattlingMonster!=null && Enemy.BattlingMonster.Attack > 1000)
    return true;
```
## 4.Bot,Enemy類<br/>
此類是一些有關Bot或Enemy的操作，以下為常用函數:<br/>
```Bot.GetMonsters()```以list型式回傳所有AI的怪獸<br/>
```Bot.GetSpellCount()```回傳AI的魔限數<br/>
```Bot.GetRemainingCount(CardId.Raiden, 3)```回傳AI的牌組裡還剩多少萊登<br/>
```Bot.IsFieldEmpty()```回傳AI是否場上為空<br/>
```Enemy.HasInMonstersZone(CardId.Raiden, true)```回傳對方場上是否有萊登且不是效果無效的狀態<br/>
```Enemy.MonsterZone[5] == null```回傳對方第五個怪獸區是否為空<br/>
舉一個例子，如何召喚刺刀:<br/>
```c#
private bool BirrelswordDragonsp()
        {           
            IList<ClientCard> material_list = new List<ClientCard>();
            foreach (ClientCard m in Bot.GetMonsters())
            {
                if(m.Id==CardId.CrystronNeedlefiber)
                {
                    material_list.Add(m);
                    break;
                }
            }
            foreach (ClientCard m in Bot.GetMonsters())
            {
                if (m.Id == CardId.Linkuriboh || m.HasType(CardType.Tuner))
                {
                    material_list.Add(m);
                    if(material_list.Count==3)
                        break;
                }
            }
            if(material_list.Count == 3)
            {
                AI.SelectMaterials(material_list);
                return true;
            }           
            return false;
        }
```
這裡是當場上有水機、粟子球或協調怪兩體，指定三個送墓特召刺刀，當然融合、同步等都可以這樣做<br/>    
## 5.重載OnNewTurn實現每回合重置變數<br/>
如果這個回合沒有使用過戲法小丑的效果，我們會想把牠叼到墓地，但如果有，就不用了。<br/>
這時我們可以在Executor下添加一個ClownUsed的全域變數，當小丑發過後效果將它設置成True，之後在相關卡發動效果時檢查是否用過了。<br/>
```c#
bool ClownUsed = false;
```
```c#
private bool PerformageTrickClownEffect()
        {
            ClownUsed = true;
            AI.SelectPosition(CardPosition.FaceUpDefence);
            return true;
        }
```
我們還需要在回合開始時重置```ClownUsed```。<br/>
Executor提供了OnNewTurn，默認回合開始時執行一遍，我们可以重載它。
```c#
public override void OnNewTurn()
        {
            ClownUsed = false;
        }
```
以下是比較好的寫法:
```c#
public override void OnNewTurn()
        {
            ClownUsed = false;
            base.OnNewTurn();
        }
```
也許在DefaultExcutor裡```重載OnNewTurn()```有一些預先寫好的判斷，重載函數最好加上```base```,才不會略過DefaultExcutor<br/>
这样，露米娜絲的判斷就可以多一个else：<br/>
```c#
private bool LuminaEffect()
        {
            if (!Bot.HasInGraveyard(CardId.Raiden) && Bot.HasInHand(CardId.Raiden))
            {
                AI.SelectCard(CardId.Raiden);
            }
            else if (!ClownUsed && Bot.HasInHand(CardId.PerformageTrickClown))
            {
                AI.SelectCard(CardId.PerformageTrickClown);
            }
            else
            {
以下略...
```
## 6.更多重載<br/>
除了OnNewTurn之外，Executor還有很多函數可以重載。一些常用的如下<br/>
```OnSelectHand```
猜拳贏決定先後攻<br/>
```OnNewPhase```
在新的階段時<br/>
```OnSelectYesNo```
當系統跳出YesNo選擇時<br/>
```OnChaining```
連鎖時<br/>
```OnChainEnd```
連鎖結束時<br/>
```OnSelectAttacker```
決定誰先攻<br/>
```OnPreBattleBetween```
決定攻擊是否進行<br/>
在這詳細介紹```OnPreBattleBetween```<br/>
AI判斷是否攻擊前，會以自己的attacker和對方的defender為參數調用一次```OnPreBattleBetween```，<br/>
如果返回值為false，則表示不攻擊，但```OnPreBattleBetween```不比較攻擊力，而是更新```RealPower```，<br/>
由AI其他部分來比較```RealPower```<br/>
以歐尼斯特為例:<br/>
```C#
public override bool OnPreBattleBetween(ClientCard attacker, ClientCard defender)
        {
            if (!defender.IsMonsterHasPreventActivationEffectInBattle())
            {
                if (attacker.Attribute == (int)CardAttribute.Light && Bot.HasInHand(CardId.Honest))
                    attacker.RealPower = attacker.RealPower + defender.Attack;
            }
            return base.OnPreBattleBetween(attacker, defender);
        }
```
如果對方的```defender```不是電光皇等阻止歐尼斯特發動效果的卡，```attacker```是光屬性，手里有歐尼斯特，<br/>
就更新attacker的```RealPower```。然后```return```被繼承的```OnPreBattleBetween```繼續處理其他狀況。<br/>
## 7.編寫AI的更多建議<br/>
* 寫AI前，先會打牌
* 看一遍已寫好的AI牌組
* 有問題開Issue問