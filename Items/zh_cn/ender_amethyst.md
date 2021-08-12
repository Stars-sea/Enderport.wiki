# 末影紫晶
传送到离玩家最近的地标

> ID: `enderport:ender_amethyst`  
> 分类: 交通运输  
> 最大堆叠: 16


## 获取
* 通过无序合成
![合成](../Images/Recipes/ender_amethyst_recipe_0.png)
* _未来将加入宝箱生成_


## 使用
* 冷却时间: 10s
* 副作用: ~~服务器可能会卡顿几 tick~~

如前文所述, 使用它将会被传送到最近的地标, 以下将详细介绍内部机制

### 地标
这里所指地标为 信标和潮涌核心, 且都被激活, 即 信标等级 > 0 或 潮涌核心活动

在玩家使用时, 将会查找 1024 格内是否存在地标^[1]^  
如果不存在, 则返还玩家一个紫晶  
如果存在, 则会让玩家等待 $\frac{距离}{100}$ 秒, 即每 100 格需等待 1s,  
等待结束, 则将玩家传送到地标附近 (半径为 3 格的立方内)


## 物品图标
<div align="center">
<div>
    <img src="../Images/Textures/ender_amethyst.png">
    <p>ender_amethyst</p>
</div>
</div>

-----
### [1]
查找地标用到的是 [Point of Interest](https://baike.baidu.com/item/POI/6336) 机制  
这里感谢 [洞穴夜莺](https://www.mcbbs.net/home.php?mod=space&uid=2853776 "mcbbs") 在帖子 [[已解决] Fabric 里如何找到离玩家最近的某一方块](https://www.mcbbs.net/forum.php?mod=viewthread&tid=1238343&page=1&extra=#pid22852257) 的回答

但实现任有问题, 因为不能用异步, 所以可能执行缓慢
