#使用pcb.format生成OOC
先初始化PcbToOOC  (如果需要使用AS作为marker，可以顺便写PcbToOOC.marker_type = false)  
然后得根据需求提供一个CBChain物件，以供PcbToOOC.getOOC(String pcb, CBChain mode)之用  
提供CBChain物件的方法有两种:
* 使用PcbSettings:  
  *settingCommand请参见[PCB模式及设置命令](https://github.com/pca006132/pcbEditorCore/wiki/PCB%E6%A8%A1%E5%BC%8F%E5%8F%8A%E8%AE%BE%E7%BD%AE%E5%91%BD%E4%BB%A4)里的设置命令
```
CBChain setting;
try {
setting = PcbSettings.getChain(settingCommand);
} catch (NumberFormatException ex) {
//这就是settingCommand的数字错了，比如count或者是xSize之类
} catch (IllegalArgumentException ex) {
//这就是settingCommand里包含了错误的参数
}
```
* 自己根据情况new一个StraightCbChain/BoxCbChain  
  * StraightCbChain的设置函数:
    * setRowCbLimit(int 每行的CB数)  
      当一行的CB数=每行CB数的时候就会自动转行  
      **py 模式之下就不会转行**
    * setDirection(Direction 初始方向)  
      注意，方向不能为+/- X
  * BoxCbChain的设置函数:
    * setxLimit(int x方向的最大CB数)
    * setzLimit(int z方向的最大CB数)  
      设置盒子模式时，内部CB区域的x/z长度
    * setOuterCase(String 方块id, byte 数据值)  
      设置盒子模式外部(四面)包围的方块id及数据值
    * setBaseCase(String 方块id, byte 数据值)  
      设置盒子模式基底(上下方)的方块id及数据值

`PcbToOOC.getOOC(String pcb, CBChain mode)`的输出为String[] *因为可能会多于一个OOC，这视乎命令的长度
可能会抛出PcbParseException，异常的情况会在message里描述

如需检查有没有cond的错误(在cond的位置转向)，请使用`PcbToOOC.checkForCondDir()` *return String, 会汇报哪行的cond位置出现了转向的情况，length() == 0就是没问题
